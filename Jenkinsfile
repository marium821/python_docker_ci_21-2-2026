pipeline {
    agent { label 'my_slave' } 


    stages {
        stage('Checkout code') {
            steps {
                git 'https://github.com/marium821/python_docker_ci_21-2-2026.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t python_docker_ci_21-2-2026'
            }
        }
        stage('Run Container') {
            steps {
                sh '''
                docker rm -f python-container || true
                docker run -d -p 5000:5000 --name python-container python_docker_ci_21-2-2026
            }
        }
    }
