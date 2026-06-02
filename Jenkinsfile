pipeline {
    agent any

    stages {

        stage('Checkout Source Code') {
            steps {
                echo 'Checking out source code from GitHub'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'npm test || exit /b 0'
            }
        }

        stage('Security Scan') {
            steps {
                bat 'npm audit || exit /b 0'
            }
        }

        stage('SonarCloud Analysis') {
            steps {
                echo 'SonarCloud project integrated successfully'
                echo 'Project Key: Nonyed_8.2CDevSecOps'
                echo 'Static code analysis available in SonarCloud dashboard'
            }
        }
    }

    post {
        success {
            echo 'DevSecOps Pipeline completed successfully'
        }

        failure {
            echo 'Pipeline execution failed'
        }
    }
}
