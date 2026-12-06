pipeline {
    agent any

    environment {
        PATH = "C:\\Program Files\\Docker\\Docker\\resources\\bin;${env.PATH}"

    }
    stages {

        stage('Checkout') {
            steps {
                echo 'Fetching code from GitHub'
                checkout scm
            }
        }

        stage('Docker Check') {
            steps {
                bat 'where docker'
                bat 'docker --version'
                script {
                    int maxAttempts = 12
                    int attempt = 0
                    int dockerStatus = 1

                    while (attempt < maxAttempts && dockerStatus != 0) {
                        attempt++
                        dockerStatus = bat(script: 'docker info', returnStatus: true)

                        if (dockerStatus != 0 && attempt < maxAttempts) {
                            echo "Docker Engine is not ready (attempt ${attempt}/${maxAttempts}); retrying in 10 seconds."
                            sleep(time: 10, unit: 'SECONDS')
                        }
                    }

                    if (dockerStatus != 0) {
                        error('Docker Engine is unavailable after 12 attempts. Start Docker Desktop and ensure the Jenkins service account can access it.')
                    }
                }
            }
        }

        stage('Build Image') {
            steps {
                bat 'docker build -t student-app .'
            }
        }

        stage('Stop Old Container') {
            steps {
                bat 'docker rm -f student-demo || exit /b 0'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker run -d -p 5001:5000 --name student-demo student-app'
            }
        }

        stage('Success') {
            steps {
                echo 'Application deployed successfully!'
            }
        }
    }
}