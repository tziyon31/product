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

    // Artifactory base (internal docker network name in your setup)
    ARTIFACTORY_BASE_URL = 'http://artifactory:8081/artifactory'
    RELEASE_REPO_URL     = "${ARTIFACTORY_BASE_URL}/libs-release-local"

    // The serverId that exists in settings.xml AND matches distributionManagement id in pom.xml
    // In your setup you used "central" for release deploys.
    RELEASE_SERVER_ID    = 'central'
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    // Product rule: Only release/* goes through CI. Others are ignored.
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
                echo "Setting Maven version to ${fullVersion}"
                mvn -s "\${MAVEN_SETTINGS}" -U versions:set -DnewVersion=${fullVersion}
                mvn -s "\${MAVEN_SETTINGS}" -U versions:commit
              """

            
              validateComLidarDependencies(baseVersion, env.MAVEN_SETTINGS)

              
              sh """
                set -euo pipefail
                echo "Building (unit tests included)"
                mvn -s "\${MAVEN_SETTINGS}" -U clean package
              """

        
              runProductIntegrationTests()

          
              sh """
                set -euo pipefail
                echo "Deploying to release repo (skip tests)"
                mvn -s "\${MAVEN_SETTINGS}" -U deploy -DskipTests \\
                  -DaltDeploymentRepository=${RELEASE_SERVER_ID}::default::${RELEASE_REPO_URL}
              """

           
              sh '''
                set -euo pipefail
                git config user.name "jenkins"
                git config user.email "jenkins@local"

                # Create annotated tag (idempotency: fail if exists)
                git tag -a "'"${fullVersion}"'" -m "Release '"${fullVersion}"'"

                # Push tag with HTTPS credentials (PAT)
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



// Extract base version x.y from release/x.y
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

// Your version function (tag-based patch bump)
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
    echo "Latest tag found: ${latestTag}"
    def parts = latestTag.split('\\.')
    patchVersion = (parts.length >= 3) ? (parts[2].toInteger() + 1) : 1
  } else {
    echo "No existing tags found, starting with patch 0"
    patchVersion = 0
  }

  def fullVersion = "${baseVersion}.${patchVersion}"
  echo "Calculated next full version: ${fullVersion}"
  return fullVersion
}

// Validates that ALL com.lidar dependencies are:
// - NOT SNAPSHOT
// - same major.minor as the release branch baseVersion (x.y.*)
def validateComLidarDependencies(String baseVersion, String mavenSettingsPath) {
  sh """
    set -euo pipefail

    # Pull only com.lidar deps (still includes transitive if Maven prints them)
    mvn -s "${mavenSettingsPath}" -q -DincludeGroupIds=com.lidar -DexcludeTransitive=false dependency:list > dep_list.txt

    # Extract "artifactId version" from typical dependency:list lines
    # Example line format (varies): "   com.lidar:analytics:jar:1.2.3:compile"
    awk '
      /com\\.lidar:/ {
        # keep only tokens that look like group:artifact:type:version
        for (i=1; i<=NF; i++) {
          if (\$i ~ /^com\\.lidar:[^:]+:[^:]+:[^:]+/) {
            split(\$i, a, ":")
            print a[2] " " a[4]
          }
        }
      }
    ' dep_list.txt | sort -u > lidar_deps.txt

    if [ ! -s lidar_deps.txt ]; then
      echo "No com.lidar dependencies found (OK)"
      exit 0
    fi

    echo "Found com.lidar dependencies:"
    cat lidar_deps.txt

    while read -r artifact ver; do
      if echo "\$ver" | grep -q "SNAPSHOT"; then
        echo "ERROR: com.lidar dependency is SNAPSHOT: \$artifact:\$ver"
        exit 1
      fi

      if ! echo "\$ver" | grep -Eq "^${baseVersion}\\.[0-9]+$"; then
        echo "ERROR: com.lidar dependency not compatible with ${baseVersion}.x: \$artifact:\$ver"
        exit 1
      fi
    done < lidar_deps.txt

    echo "Dependency validation PASSED."
  """
}

// Product integration tests runner:
// - If your repo has a script, this will use it.
// - Otherwise, it will fail fast so you don't "think" you tested when you didn't.
def runProductIntegrationTests() {
  sh """
    set -euo pipefail

    if [ -f ./run_integration_tests.sh ]; then
      echo "Running ./run_integration_tests.sh"
      chmod +x ./run_integration_tests.sh
      ./run_integration_tests.sh
      exit 0
    fi

    if [ -f ./product.zip ]; then
      echo "product.zip found but no run_integration_tests.sh"
      echo "ERROR: Please provide run_integration_tests.sh (recommended) to run IT using analytics+telemetry in the zip."
      exit 1
    fi

    echo "ERROR: No integration test entrypoint found."
    echo "Add run_integration_tests.sh (preferred) OR ensure the repo contains product.zip + a known command."
    exit 1
  """
}
