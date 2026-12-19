
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        AWS_REGION = 'ap-southeast-2'
        AWS_ACCOUNT_ID = '428819150292'
        ECR_REGISTRY = '428819150292.dkr.ecr.ap-southeast-2.amazonaws.com'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Images') {
            steps {
                sh '''
                    docker build -t sportzone-frontend:${IMAGE_TAG} ./frontend
                    docker build -t sportzone-backend:${IMAGE_TAG} ./backend
                '''
            }
        }

        stage('Login to ECR') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-ecr-credentials-new'
                ]]) {
                    sh '''
                        aws ecr get-login-password --region ${AWS_REGION} |
                        docker login --username AWS --password-stdin ${ECR_REGISTRY}
                    '''
                }
            }
        }

        stage('Push Images to ECR') {
            steps {
                sh '''
                    docker tag sportzone-frontend:${IMAGE_TAG} ${ECR_REGISTRY}/sportzone-frontend:${IMAGE_TAG}
                    docker tag sportzone-backend:${IMAGE_TAG} ${ECR_REGISTRY}/sportzone-backend:${IMAGE_TAG}

                    docker push ${ECR_REGISTRY}/sportzone-frontend:${IMAGE_TAG}
                    docker push ${ECR_REGISTRY}/sportzone-backend:${IMAGE_TAG}
                '''
            }
        }
    }

    post {
        success {
            echo 'SportZone images successfully pushed to ECR!'
        }
        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}

