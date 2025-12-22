def validateComLidarDependencies(String baseVersion, String mavenSettingsPath) {
  withEnv(["BASE_VERSION=${baseVersion}", "MAVEN_SETTINGS_PATH=${mavenSettingsPath}"]) {
    sh '''
      set -euo pipefail

      # Pull only com.lidar deps (still includes transitive if Maven prints them)
      mvn -s "$MAVEN_SETTINGS_PATH" -q -DincludeGroupIds=com.lidar -DexcludeTransitive=false dependency:list > dep_list.txt

      # Extract "artifactId version" from typical dependency:list lines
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

      echo "Found com.lidar dependencies:"
      cat lidar_deps.txt

      while read -r artifact ver; do
        if echo "$ver" | grep -q "SNAPSHOT"; then
          echo "ERROR: com.lidar dependency is SNAPSHOT: $artifact:$ver"
          exit 1
        fi

        if ! echo "$ver" | grep -Eq "^${BASE_VERSION}\\.[0-9]+$"; then
          echo "ERROR: com.lidar dependency not compatible with ${BASE_VERSION}.x: $artifact:$ver"
          exit 1
        fi
      done < lidar_deps.txt

      echo "Dependency validation PASSED."
    '''
  }
}
