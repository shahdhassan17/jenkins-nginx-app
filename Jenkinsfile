pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build Image') {
            steps { sh 'docker build -t demo-nginx:latest .' }
        }
        stage('Run Container') {
            steps {
                sh '''
                    docker rm -f nginx-container || true
                    docker network create demo-net || true
                    docker run -d --name nginx-container --network demo-net -p 8090:80 demo-nginx:latest
                '''
            }
        }
        stage('Verify') {
            steps {
                sh '''
                    sleep 5
                    docker ps --filter "name=nginx-container"
                    docker run --rm --network demo-net curlimages/curl -s http://nginx-container:80
                '''
            }
        }
    }
}
