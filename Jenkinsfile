
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Python') {
            steps {
                sh 'python3 --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'pip3 install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'python3 -m pytest -v'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t end-to-end-devops-app:1.0 -f docker/Dockerfile .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh 'docker images end-to-end-devops-app'
            }
        }
    }
}
