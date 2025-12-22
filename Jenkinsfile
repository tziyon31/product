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

  stages {
    stage('Verify Artifactory') {
      steps {
        withCredentials([
          usernamePassword(
            credentialsId: 'artifactory-jenkins',
            usernameVariable: 'ARTIFACTORY_USERNAME',
            passwordVariable: 'ARTIFACTORY_PASSWORD'
          )
        ]) {
          configFileProvider([
            configFile(
              fileId: 'artifactory-maven-settings',
              targetLocation: 'settings.xml'
            )
          ]) {
            sh '''
              echo "=== Tool versions ==="
              java -version
              mvn -version

              echo "=== Verifying Artifactory communication ==="
              mvn -s settings.xml -U clean deploy -DskipTests
            '''
          }
        }
      }
    }
  }
}

