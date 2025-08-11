pipeline {
    agent any

    environment {
        COMPOSE_FILE = 'docker-compose.yml'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Yashas-IValue/Jenkins-Demo.git'
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker-compose build'
            }
        }

        stage('Run Containers') {
            steps {
                sh 'docker-compose up -d'
            }
        }

        stage('Test Backend API') {
            steps {
                // Wait a moment for services to start
                sh 'sleep 5'
                sh 'curl -f http://localhost:5000/api || exit 1'
            }
        }

        stage('Test Frontend') {
            steps {
                sh 'curl -f http://localhost:8095 || exit 1'
            }
        }
    }

    post {
        always {
            sh 'docker-compose down'
        }
    }
}

