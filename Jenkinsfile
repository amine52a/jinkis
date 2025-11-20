pipeline {
    agent any

    tools {
        // Adjust these names to the ones configured in your Jenkins tools
        jdk 'JDK11'      // Name of your JDK installation in Jenkins
        maven 'Maven3'   // Name of your Maven installation in Jenkins
    }

    stages {
        stage('Checkout') {
            steps {
                // Clone your GitHub repository
                git branch: 'main', url: 'https://github.com/amine52a/jinkis.git'
            }
        }

        stage('Build') {
            steps {
                // Run Maven clean and package
                sh 'mvn clean package'
            }
        }

        stage('Archive') {
            steps {
                // Archive the JAR produced in target/
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            echo "Build succeeded! Artifact is in target folder."
        }
        failure {
            echo "Build failed! Check the logs."
        }
    }
}
