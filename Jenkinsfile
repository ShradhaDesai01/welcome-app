
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out Welcome App...'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Welcome App...'
            }
        }

        stage('Test') {
            steps {
                script {
                    if (fileExists('index.html')) {
                        echo 'Test Passed: index.html found!'
                    } else {
                        error 'Test Failed: index.html missing!'
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'docker build -t welcome-app .'
                    } else {
                        bat '"C:/Users/ASUS/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" build -t welcome-app .'
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Welcome App pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the errors!'
        }
    }
}