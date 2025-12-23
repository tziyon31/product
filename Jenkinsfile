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
    RELEASE_SERVER_ID    = 'central'
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    // Product rule: Only release/* goes through CI. Other branches are ignored.
    stage('Guard: product only release/*') {
      when {
        not { branch 'release/*' }
      }
      steps {
        script {
          echo "   Product CI rule: ignoring branch '${env.BRANCH_NAME}'. Only 'release/*' branches run CI."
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
              def baseVersion = getReleaseBaseVersion()
              def fullVersion = determineNextVersion()

              echo "Release branch base version: ${baseVersion}"
              echo "Calculated release version: ${fullVersion}"

              sh """
                set -euo pipefail
                echo "Setting Maven version to ${fullVersion}"
                mvn -s "\${MAVEN_SETTINGS}" -U versions:set -DnewVersion=${fullVersion}
                mvn -s "\${MAVEN_SETTINGS}" -U versions:commit
                
                echo "Updating com.lidar dependency properties to ${fullVersion}"
                mvn -s "\${MAVEN_SETTINGS}" -U versions:set-property -Dproperty=lidar.telemetry.version -DnewVersion=${fullVersion}
                mvn -s "\${MAVEN_SETTINGS}" -U versions:set-property -Dproperty=lidar.analytics.version -DnewVersion=${fullVersion}
                mvn -s "\${MAVEN_SETTINGS}" -U versions:commit
              """

              // FIX 1: validation that actually catches product pulling 99-SNAPSHOT via assembly/properties
              validateProductComLidarVersions(baseVersion, env.MAVEN_SETTINGS)

              sh """
                set -euo pipefail
                echo "Building (unit tests included)"
                mvn -s "\${MAVEN_SETTINGS}" -U clean package
              """

              // FIX 2: run integration tests from the produced product zip
              runProductIntegrationTestsFromZip(fullVersion, env.MAVEN_SETTINGS)

              sh """
                set -euo pipefail
                echo "Deploying to release repo (skip tests)"
                mvn -s "\${MAVEN_SETTINGS}" -U deploy -DskipTests \\
                  -DaltDeploymentRepository=${RELEASE_SERVER_ID}::default::${RELEASE_REPO_URL}
              """

              // Push tag WITHOUT Groovy-interpolating secrets (prevents the Jenkins warning)
              withEnv(["RELEASE_TAG=${fullVersion}"]) {
                sh '''
                  set -euo pipefail
                  git config user.name "jenkins"
                  git config user.email "jenkins@local"

                  git tag -a "$RELEASE_TAG" -m "Release $RELEASE_TAG"

                  origin_url="$(git config --get remote.origin.url | sed 's#^https://##')"
                  git remote set-url origin "https://${GIT_USERNAME}:${GIT_PASSWORD}@${origin_url}"
                  git push origin "$RELEASE_TAG"
                '''
              }
            }
          }
        }
      }
    }
  }
}


// ----------------------------
// Functions (below pipeline)
// ----------------------------

// Extract base version x.y from release/x.y
def getReleaseBaseVersion() {
  def branchName = env.BRANCH_NAME ?: ""
  if (!branchName.startsWith("release/")) {
    error "getReleaseBaseVersion called on non-release branch: ${branchName}"
  }

  def baseVersion = branchName.replaceFirst(/^release\//, '')
  if (!(baseVersion ==~ /^[0-9]+\.[0-9]+$/)) {
    error "Invalid release branch format. Expected release/x.y but got: ${branchName}"
  }
  return baseVersion
}

// Tag-based patch bump: release/x.y -> x.y.(patch+1)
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

// Product-specific validation:
// - product often pulls telemetry/analytics via properties + assembly (so dependency:list can show "no deps").
// - We validate *resolved* versions of likely properties, and we also hard-fail if assembly/pom contains SNAPSHOT for com.lidar.
def validateProductComLidarVersions(String baseVersion, String mavenSettingsPath) {
  withEnv(["BASE_VERSION=${baseVersion}", "MVN_SETTINGS=${mavenSettingsPath}"]) {
    sh '''
      set -euo pipefail

      echo "=== Validating com.lidar versions for product release BASE_VERSION=${BASE_VERSION} ==="

      # 1) Hard fail if repo files explicitly reference SNAPSHOT for com.lidar (pom/assembly are the common places)
      # Only check XML and properties files, exclude Jenkinsfile and other non-dependency files
      if grep -RIn --exclude-dir=target --exclude-dir=.git --include="*.xml" --include="*.properties" "com\\.lidar" . | grep -E "SNAPSHOT" >/dev/null 2>&1; then
        echo "ERROR: Found SNAPSHOT reference for com.lidar in repository files:"
        grep -RIn --exclude-dir=target --exclude-dir=.git --include="*.xml" --include="*.properties" "com\\.lidar" . | grep -E "SNAPSHOT" || true
        exit 1
      fi

      # 2) Evaluate common version properties (if they exist) and enforce: not SNAPSHOT + same major.minor
      # If a property doesn't exist, mvn will print an error; we treat missing as "skip".
      eval_prop () {
        local expr="$1"
        mvn -s "$MVN_SETTINGS" -q -DforceStdout -Dexpression="$expr" help:evaluate 2>/dev/null || true
      }

      TELEMETRY_VER="$(eval_prop lidar.telemetry.version | tr -d '\\r' | tail -1 | xargs || true)"
      ANALYTICS_VER="$(eval_prop lidar.analytics.version | tr -d '\\r' | tail -1 | xargs || true)"

      check_ver () {
        local name="$1"
        local ver="$2"
        if [ -z "$ver" ]; then
          echo "Info: $name not defined (skipping property check)."
          return 0
        fi
        if echo "$ver" | grep -qi "SNAPSHOT"; then
          echo "ERROR: $name is SNAPSHOT: $ver"
          exit 1
        fi
        if ! echo "$ver" | grep -Eq "^${BASE_VERSION}\\.[0-9]+$"; then
          echo "ERROR: $name not compatible with ${BASE_VERSION}.x : $ver"
          exit 1
        fi
        echo "OK: $name=$ver"
      }

      check_ver "lidar.telemetry.version" "$TELEMETRY_VER"
      check_ver "lidar.analytics.version" "$ANALYTICS_VER"

      echo "Dependency/version validation PASSED."
    '''
  }
}


def runProductIntegrationTestsFromZip(String fullVersion, String mavenSettingsPath) {
  // 1) Fetch full tests suite from testing repo into tests-full.txt
  fetchTestsFullFromTestingRepo()

  // 2) Split tests-full.txt into two shards
  sh '''
    set -euo pipefail

    if [ ! -f "tests-full.txt" ]; then
      echo "ERROR: tests-full.txt not found in workspace"
      ls -la || true
      exit 1
    fi

    echo "=== Splitting tests-full.txt into two shards ==="
    split -n l/2 tests-full.txt tests-part-
    mv tests-part-aa tests-part-1.txt
    mv tests-part-ab tests-part-2.txt
  '''

  // 3) Validate and extract product jars (once, shared by both shards)
  validateAndExtractProductJars(fullVersion, mavenSettingsPath)

  // 4) Run simulator twice in parallel against the same extracted zip, with different test shards
  parallel(
    shard1: {
      runProductShardFromZip(mavenSettingsPath, 'tests-part-1.txt', 'shard1')
    },
    shard2: {
      runProductShardFromZip(mavenSettingsPath, 'tests-part-2.txt', 'shard2')
    }
  )
}

def fetchTestsFullFromTestingRepo() {
  dir('testing-suite') {
    deleteDir()

    checkout([
      $class: 'GitSCM',
      branches: [[name: '*/master']],
      userRemoteConfigs: [[
        url: 'https://gitlab.com/tziyon31/testing.git',
        credentialsId: 'gitlab-https'
      ]],
      extensions: [
        [$class: 'SparseCheckoutPaths', sparseCheckoutPaths: [[path: 'tests-full.txt']]],
        [$class: 'CloneOption', shallow: true, noTags: true, depth: 1, timeout: 10]
      ]
    ])

    sh """
      set -euo pipefail
      echo "=== Fetching tests-full.txt from testing repo into workspace ==="
      cp -f tests-full.txt "${WORKSPACE}/tests-full.txt"
    """
  }
}

def validateAndExtractProductJars(String fullVersion, String mavenSettingsPath) {
  withEnv(["RELEASE_VER=${fullVersion}", "MVN_SETTINGS=${mavenSettingsPath}"]) {
    sh '''
      set -euo pipefail

      echo "=== Locating product zip for RELEASE_VER=${RELEASE_VER} ==="
      ZIP_CANDIDATE="$(ls -1 target/*"${RELEASE_VER}"*leader-lidar*.zip 2>/dev/null | head -1 || true)"
      if [ -z "$ZIP_CANDIDATE" ]; then
        ZIP_CANDIDATE="$(ls -1 target/*leader-lidar*.zip 2>/dev/null | head -1 || true)"
      fi

      if [ -z "$ZIP_CANDIDATE" ]; then
        echo "ERROR: Could not find product zip in target/. Build produced no leader-lidar zip."
        ls -la target || true
        exit 1
      fi

      echo "Using product zip: $ZIP_CANDIDATE"

      rm -rf it_tmp
      mkdir -p it_tmp
      unzip -q "$ZIP_CANDIDATE" -d it_tmp

      TELEMETRY_JAR="$(ls -1 it_tmp/telemetry-*.jar | head -n 1)"
      ANALYTICS_JAR="$(ls -1 it_tmp/analytics-*.jar | head -n 1)"

      if [ -z "$TELEMETRY_JAR" ] || [ -z "$ANALYTICS_JAR" ]; then
        echo "ERROR: Could not find telemetry or analytics JARs in zip"
        echo "Zip contents:"
        ls -la it_tmp || true
        exit 1
      fi

      echo "Found JARs in zip:"
      echo "  TELEMETRY_JAR=$TELEMETRY_JAR"
      echo "  ANALYTICS_JAR=$ANALYTICS_JAR"

      echo "=== Validating JAR versions inside zip against RELEASE_VER=${RELEASE_VER} ==="

      if echo "$TELEMETRY_JAR" | grep -qi "SNAPSHOT"; then
        echo "ERROR: Telemetry jar inside zip is SNAPSHOT: $TELEMETRY_JAR"
        exit 1
      fi

      if echo "$ANALYTICS_JAR" | grep -qi "SNAPSHOT"; then
        echo "ERROR: Analytics jar inside zip is SNAPSHOT: $ANALYTICS_JAR"
        exit 1
      fi

      if ! echo "$TELEMETRY_JAR" | grep -q "${RELEASE_VER}"; then
        echo "ERROR: Telemetry jar version in zip does not match RELEASE_VER=${RELEASE_VER}: $TELEMETRY_JAR"
        exit 1
      fi

      if ! echo "$ANALYTICS_JAR" | grep -q "${RELEASE_VER}"; then
        echo "ERROR: Analytics jar version in zip does not match RELEASE_VER=${RELEASE_VER}: $ANALYTICS_JAR"
        exit 1
      fi

      echo "Zip JAR version validation PASSED."
    '''
  }
}

def runSimulatorOnProductJars(String mavenSettingsPath) {
  withEnv(["MVN_SETTINGS=${mavenSettingsPath}"]) {
    sh '''
      set -euo pipefail

      echo "=== Downloading simulator from Artifactory ==="
      mvn -s "${MVN_SETTINGS}" -U dependency:copy -Dtransitive=false \
        -Dartifact=com.lidar:simulator:99-SNAPSHOT:jar \
        -DoutputDirectory=it_tmp

      SIMULATOR_JAR="$(ls -1 it_tmp/simulator-*.jar | head -n 1)"
      if [ -z "$SIMULATOR_JAR" ]; then
        echo "ERROR: Could not find simulator JAR"
        ls -la it_tmp || true
        exit 1
      fi

      TELEMETRY_JAR="$(ls -1 it_tmp/telemetry-*.jar | head -n 1)"
      ANALYTICS_JAR="$(ls -1 it_tmp/analytics-*.jar | head -n 1)"

      echo "Found simulator: $SIMULATOR_JAR"

      echo "=== Verifying tests.txt exists (simulator requirement) ==="
      test -f "${WORKSPACE}/tests.txt"

      echo "=== Running simulator with product JARs ==="
      java -cp "${SIMULATOR_JAR}:${TELEMETRY_JAR}:${ANALYTICS_JAR}" com.lidar.simulation.Simulator

      echo "Integration tests PASSED."
    '''
  }
}

// Run a single shard of product integration tests from the already-extracted zip
def runProductShardFromZip(String mavenSettingsPath, String testsFile, String shardName) {
  withEnv(["MVN_SETTINGS=${mavenSettingsPath}", "TESTS_FILE=${testsFile}", "SHARD_NAME=${shardName}"]) {
    dir("it-${shardName}") {
      sh '''
        set -euo pipefail

        echo "=== [${SHARD_NAME}] Preparing tests from ${TESTS_FILE} ==="
        cp -f "../${TESTS_FILE}" tests.txt
        test -f "tests.txt"

        echo "=== [${SHARD_NAME}] Downloading simulator from Artifactory ==="
        mvn -s "${MVN_SETTINGS}" -U dependency:copy -Dtransitive=false \
          -Dartifact=com.lidar:simulator:99-SNAPSHOT:jar \
          -DoutputDirectory=../it_tmp

        SIMULATOR_JAR="$(ls -1 ../it_tmp/simulator-*.jar | head -n 1)"
        TELEMETRY_JAR="$(ls -1 ../it_tmp/telemetry-*.jar | head -n 1)"
        ANALYTICS_JAR="$(ls -1 ../it_tmp/analytics-*.jar | head -n 1)"

        if [ -z "$SIMULATOR_JAR" ] || [ -z "$TELEMETRY_JAR" ] || [ -z "$ANALYTICS_JAR" ]; then
          echo "ERROR: Missing simulator/telemetry/analytics JARs in it_tmp"
          ls -la ../it_tmp || true
          exit 1
        fi

        echo "=== [${SHARD_NAME}] Running simulator with product JARs ==="
        java -cp "${SIMULATOR_JAR}:${TELEMETRY_JAR}:${ANALYTICS_JAR}" com.lidar.simulation.Simulator
      '''
    }
  }
}
