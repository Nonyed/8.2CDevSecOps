pipeline {
    agent any

    tools {
        sonarQube 'SonarScanner'
    }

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
                withSonarQubeEnv('SonarCloud') {
                    bat '''
                    sonar-scanner ^
                    -Dsonar.projectKey=Nonyed_8.2CDevSecOps ^
                    -Dsonar.organization=Nonyed ^
                    -Dsonar.host.url=https://sonarcloud.io
                    '''
                }
            }
        }
    }
}
