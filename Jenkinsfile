
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Create Python Environment') {
            steps {
                sh '''
                    python3 -m venv /tmp/jenkins-venv
                    /tmp/jenkins-venv/bin/python --version
                    /tmp/jenkins-venv/bin/python -m pip --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    /tmp/jenkins-venv/bin/python -m pip install -r requirements.txt
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                    /tmp/jenkins-venv/bin/python -m pytest -v
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t end-to-end-devops-app:1.0 -f docker/Dockerfile .
                '''
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh '''
                    docker images end-to-end-devops-app
                '''
            }
        }

        stage('Push Docker Image to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKERHUB_USERNAME',
                    passwordVariable: 'DOCKERHUB_PASSWORD'
                )]) {
                    sh '''
                        set +x
                        echo "$DOCKERHUB_PASSWORD" | docker login -u "$DOCKERHUB_USERNAME" --password-stdin

                        docker tag end-to-end-devops-app:1.0 "$DOCKERHUB_USERNAME/end-to-end-devops-app:1.0"

                        docker push "$DOCKERHUB_USERNAME/end-to-end-devops-app:1.0"

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: End-to-End DevOps Pipeline completed!'
        }

        failure {
            echo 'FAILURE: Pipeline execution failed. Check the console output.'
        }

        always {
            echo 'Jenkins pipeline execution finished.'
        }
    }
}

