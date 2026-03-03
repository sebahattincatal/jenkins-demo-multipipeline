pipeline {
    agent any

    environment {
        IMAGE_NAME = "sebahattin/myapi"
        REGISTRY = "docker.io"
        VERSION = "${env.BUILD_NUMBER}"
    }

    stages {

        stage('Debug Environment') {
            steps {
                script {
                    echo "BRANCH_NAME = ${env.BRANCH_NAME}"
                }
                sh 'printenv'
            }
        }
        
        stage('Determine Environment') {
            steps {
                script {
                    if (env.BRANCH_NAME.startsWith("feature")) {
                        env.DEPLOY_ENV = "dev"
                    } 
                    else if (env.BRANCH_NAME == "develop") {
                        env.DEPLOY_ENV = "test"
                    } 
                    else if (env.BRANCH_NAME.startsWith("release")) {
                        env.DEPLOY_ENV = "prep"
                    } 
                    else if (env.BRANCH_NAME == "origin/main") {
                        env.DEPLOY_ENV = "prod"
                    } 
                    else {
                        error("Unknown branch strategy")
                    }
                }
            }
        }

        stage('Restore & Build') {
            steps {
                sh 'dotnet restore'
                sh 'dotnet build --configuration Release'
            }
        }

        stage('Publish') {
            steps {
                sh 'dotnet publish -c Release -o publish'
            }
        }

        stage('Docker Build') {
            steps {
                sh """
                docker build -t ${IMAGE_NAME}:${VERSION} .
                docker tag ${IMAGE_NAME}:${VERSION} ${IMAGE_NAME}:${DEPLOY_ENV}
                """
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-cred',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh """
                    echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
                    docker push ${IMAGE_NAME}:${VERSION}
                    docker push ${IMAGE_NAME}:${DEPLOY_ENV}
                    """
                }
            }
        }

        stage('Approve Production') {
            when {
                expression { env.DEPLOY_ENV == "prod" }
            }
            steps {
                input message: "Production deploy onayı verilsin mi?"
            }
        }

        stage('Deploy') {
            steps {
                script {
                    def sshCred = ""
                    if (env.DEPLOY_ENV == "dev") {
                        sshCred = "ssh-dev"
                    } else if (env.DEPLOY_ENV == "test") {
                        sshCred = "ssh-test"
                    } else if (env.DEPLOY_ENV == "prep") {
                        sshCred = "ssh-prep"
                    } else if (env.DEPLOY_ENV == "prod") {
                        sshCred = "ssh-prod"
                    }

                    sshagent([sshCred]) {
                        sh """
                        ssh user@${DEPLOY_ENV}-server '
                        docker pull ${IMAGE_NAME}:${DEPLOY_ENV}
                        docker stop myapi || true
                        docker rm myapi || true
                        docker run -d --name myapi -p 5000:80 ${IMAGE_NAME}:${DEPLOY_ENV}
                        '
                        """
                    }
                }
            }
        }
    }

    post {
        success {
            echo "Deployment to ${DEPLOY_ENV} başarılı"
        }
        failure {
            echo "Pipeline başarısız"
        }
    }
}
