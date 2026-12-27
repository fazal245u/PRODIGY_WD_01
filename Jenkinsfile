pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/YOUR_USERNAME/Jenkins-Docker-Project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-web-app:latest .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker rm -f my-web-container || true'
            }
        }

        stage('Deploy Container') {
            steps {
                sh 'docker run -d -p 8081:80 --name my-web-container my-web-app:latest'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                sh 'curl -f http://localhost:8081'
            }
        }
    }
}
