pipeline {
  agent any

  tools {
    maven 'Maven-3.6.2'
    jdk   'OpenJDK8'
  }

  options {
    timestamps()
    disableConcurrentBuilds()
  }

  environment {
    MAVEN_SETTINGS_FILE_ID = 'artifactory-maven-settings'

    ARTIFACTORY_BASE_URL = 'http://artifactory:8081/artifactory'
    RELEASE_REPO_URL     = "${ARTIFACTORY_BASE_URL}/libs-release-local"

    RELEASE_SERVER_ID    = 'central'
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Guard: product only release/*') {
      when {
        not { branch 'release/*' }
      }
      steps {
        script {
          echo "Product CI rule: ignoring branch '${env.BRANCH_NAME}'. Only 'release/*' branches run CI."
          currentBuild.result = 'NOT_BUILT'
        }
      }
    }

    stage('Release: Build, Validate Deps, Integration, Publish, Tag') {
      when {
        branch 'release/*'
      }
      steps {
        withCredentials([
          usernamePassword(
            credentialsId: 'artifactory-jenkins',
            usernameVariable: 'ARTIFACTORY_USERNAME',
            passwordVariable: 'ARTIFACTORY_PASSWORD'
          ),
          usernamePassword(
            credentialsId: 'gitlab-https',
            usernameVariable: 'GIT_USERNAME',
            passwordVariable: 'GIT_PASSWORD'
          )
        ]) {
          configFileProvider([
            configFile(fileId: "${MAVEN_SETTINGS_FILE_ID}", variable: 'MAVEN_SETTINGS')
          ]) {
            script {

              def fullVersion = determineNextVersion()
              def baseVersion = getReleaseBaseVersion()

              echo "Release branch base version: ${baseVersion}"
              echo "Calculated release version: ${fullVersion}"

              sh """
                set -euo pipefail
                mvn -s "\${MAVEN_SETTINGS}" -U versions:set -DnewVersion=${fullVersion}
                mvn -s "\${MAVEN_SETTINGS}" -U versions:commit
              """

              validateComLidarDependencies(baseVersion, env.MAVEN_SETTINGS)

              sh """
                set -euo pipefail
                mvn -s "\${MAVEN_SETTINGS}" -U clean package
              """

              runProductIntegrationTests()

              sh """
                set -euo pipefail
                mvn -s "\${MAVEN_SETTINGS}" -U deploy -DskipTests \\
                  -DaltDeploymentRepository=${RELEASE_SERVER_ID}::default::${RELEASE_REPO_URL}
              """

              sh '''
                set -euo pipefail
                git config user.name "jenkins"
                git config user.email "jenkins@local"

                git tag -a "'"${fullVersion}"'" -m "Release '"${fullVersion}"'"

                origin_url="$(git config --get remote.origin.url | sed 's#^https://##')"
                git remote set-url origin "https://${GIT_USERNAME}:${GIT_PASSWORD}@${origin_url}"
                git push origin "'"${fullVersion}"'"
              '''
            }
          }
        }
      }
    }
  }
}

/* ===================== FUNCTIONS ===================== */

def getReleaseBaseVersion() {
  def branchName = env.BRANCH_NAME ?: ""
  if (!branchName.startsWith("release/")) {
    error "getReleaseBaseVersion called on non-release branch: ${branchName}"
  }

  def baseVersion = branchName.replaceFirst(/^release\//, '')
  if (!(baseVersion ==~ /^[0-9]+\\.[0-9]+$/)) {
    error "Invalid release branch format. Expected release/x.y but got: ${branchName}"
  }
  return baseVersion
}

def determineNextVersion() {
  def branchName = env.BRANCH_NAME ?: ""
  if (!branchName.startsWith("release/")) {
    error "determineNextVersion called on non-release branch: ${branchName}"
  }

  def baseVersion = getReleaseBaseVersion()
  echo "Base version from branch: ${baseVersion}"

  def latestTag = sh(
    script: "git tag -l 'v${baseVersion}.*' '${baseVersion}.*' | sed 's/^v//' | sort -V | tail -1",
    returnStdout: true
  ).trim()

  int patchVersion = 0
  if (latestTag) {
    def parts = latestTag.split('\\.')
    patchVersion = (parts.length >= 3) ? parts[2].toInteger() + 1 : 1
  }

  def fullVersion = "${baseVersion}.${patchVersion}"
  echo "Calculated next full version: ${fullVersion}"
  return fullVersion
}

/* ===== FIXED FUNCTION ===== */
def validateComLidarDependencies(String baseVersion, String mavenSettingsPath) {
  withEnv([
    "BASE_VERSION=${baseVersion}",
    "MAVEN_SETTINGS_PATH=${mavenSettingsPath}"
  ]) {
    sh '''
      set -euo pipefail

      mvn -s "$MAVEN_SETTINGS_PATH" -q \
        -DincludeGroupIds=com.lidar \
        -DexcludeTransitive=false \
        dependency:list > dep_list.txt

      awk '
        /com\\.lidar:/ {
          for (i=1; i<=NF; i++) {
            if ($i ~ /^com\\.lidar:[^:]+:[^:]+:[^:]+/) {
              split($i, a, ":")
              print a[2] " " a[4]
            }
          }
        }
      ' dep_list.txt | sort -u > lidar_deps.txt

      if [ ! -s lidar_deps.txt ]; then
        echo "No com.lidar dependencies found (OK)"
        exit 0
      fi

      cat lidar_deps.txt

      while read -r artifact ver; do
        if echo "$ver" | grep -q SNAPSHOT; then
          echo "ERROR: SNAPSHOT dependency: $artifact:$ver"
          exit 1
        fi

        if ! echo "$ver" | grep -Eq "^${BASE_VERSION}\\.[0-9]+$"; then
          echo "ERROR: incompatible version: $artifact:$ver"
          exit 1
        fi
      done < lidar_deps.txt

      echo "Dependency validation PASSED"
    '''
  }
}

def runProductIntegrationTests() {
  sh '''
    set -euo pipefail

    if [ -f ./run_integration_tests.sh ]; then
      chmod +x ./run_integration_tests.sh
      ./run_integration_tests.sh
      exit 0
    fi

    echo "ERROR: No integration test entrypoint found"
    exit 1
  '''
}
