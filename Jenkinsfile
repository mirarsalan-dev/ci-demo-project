pipeline {
    // Defines where the pipeline runs. 'any' grabs the first available Jenkins agent.
    agent any

    // Defines global variables accessible anywhere in the pipeline
    environment {
        APP_ENV = 'ci'
        // Add other variables here, like credentials or paths
    }

    // Pipeline-specific options for better resource management
    options {
        buildDiscarder(logRotator(numToKeepStr: '10')) // Keeps only the last 10 builds to save disk space
        timestamps()                                   // Adds timestamps to the Console Output logs
        timeout(time: 30, unit: 'MINUTES')             // Kills the build if it takes longer than 30 minutes
        disableConcurrentBuilds()                      // Prevents older builds from overlapping with newer ones
    }

    // The core phases of your CI process
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code from source control...'
                // 'checkout scm' is automatic in Pipeline from SCM, but good to make explicitly visible in Stage View
                checkout scm 
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing required packages...'
                // e.g., sh 'npm ci' or 'pip install -r requirements.txt'
            }
        }

        stage('Build') {
            steps {
                echo 'Compiling/Building the application...'
                // e.g., sh 'npm run build' or 'docker build -t my-app .'
            }
        }

        stage('Test') {
            steps {
                echo 'Running unit and integration tests...'
                // e.g., sh 'npm test' or 'pytest'
            }
            post {
                always {
                    echo 'Publishing test results...'
                    // e.g., junit '**/target/surefire-reports/TEST-*.xml'
                }
            }
        }
    }

    // Actions that run at the very end of the pipeline, based on the final status
    post {
        success {
            echo '✅ Pipeline completed successfully! Ready for deployment.'
            // You could add a step here to send a Slack or email notification
        }
        failure {
            echo '❌ Pipeline failed. Please check the Console Output for errors.'
        }
        always {
            echo '🧹 Cleaning up the workspace to prevent leftover files...'
            cleanWs() // This requires the Workspace Cleanup Plugin
        }
    }
}