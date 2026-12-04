pipeline {
    agent any

    environment {
        TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test') {
            steps {
                sh '''
                  docker run --rm -v "$PWD/product-service":/app -w /app node:20-alpine node --check server.js
                  docker run --rm -v "$PWD/order-service":/app -w /app node:20-alpine node --check server.js
                '''
            }
        }

        stage('Build Docker Images') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                      docker build -t $DH_USER/devopsmart-product:$TAG  ./product-service
                      docker build -t $DH_USER/devopsmart-order:$TAG    ./order-service
                      docker build -t $DH_USER/devopsmart-frontend:$TAG -f frontend/Dockerfile .
                    '''
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                      echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                      docker push $DH_USER/devopsmart-product:$TAG
                      docker push $DH_USER/devopsmart-order:$TAG
                      docker push $DH_USER/devopsmart-frontend:$TAG
                    '''
                }
            }
        }

        stage('Deploy to Docker Swarm') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                      export DH_USER TAG
                      docker stack deploy -c docker-stack.yml devopsmart
                      docker service ls
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
            sh 'docker image prune -f || true'
        }
    }
}