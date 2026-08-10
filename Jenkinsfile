pipeline {
    agent any // Runs on any available Jenkins agent

    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
                // Add your build commands here (e.g., sh 'npm install' or sh 'mvn clean package')
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                // Add your test commands here (e.g., sh 'npm test')
            }
        }
    }
    post {
        always {
            echo 'Pipeline finished.'
        }
    }
}