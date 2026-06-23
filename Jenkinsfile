pipeline {
    agent any
    environment {
        AWS_REGION   = 'us-east-1'
        ACCOUNT_ID   = '792126555869'
        ECR_REPO     = "${ACCOUNT_ID}.dkr.ecr.us-east-1.amazonaws.com/hello-world-app"
        IMAGE_TAG    = "${env.BUILD_NUMBER}"
        CLUSTER_NAME = 'challenge-cluster'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${ECR_REPO}:${IMAGE_TAG} ./hello-world-app"
            }
        }

        stage('Push to ECR') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials'
                ]]) {
                    sh """
                        aws ecr get-login-password --region ${AWS_REGION} \
                          | docker login --username AWS --password-stdin ${ECR_REPO}
                        docker push ${ECR_REPO}:${IMAGE_TAG}
                    """
                }
            }
        }

        stage('Update kubeconfig') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials'
                ]]) {
                    sh """
                        aws eks update-kubeconfig \
                          --name ${CLUSTER_NAME} \
                          --region ${AWS_REGION}
                    """
                }
            }
        }

        stage('Deploy to EKS') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
                    sh """
                        kubectl set image deployment/hello-world-app \
                          hello-world-app=${ECR_REPO}:${IMAGE_TAG}
                        kubectl rollout status deployment/hello-world-app --timeout=120s
                    """
                }
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${ECR_REPO}:${IMAGE_TAG} deployed to EKS."
        }
        failure {
            echo "Pipeline failed at stage. Check logs above."
        }
    }
}