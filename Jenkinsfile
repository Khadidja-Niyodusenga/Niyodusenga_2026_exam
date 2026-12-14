
pipeline {
    agent {
        docker {
            image 'node:22-alpine'
        }
    }

    options {
        timestamps()
        timeout(time: 20, unit: 'MINUTES')
    }

    environment {
        IMAGE_NAME = 'hadidjaniyodusenga/bmi-calculator'
    }

    stages {
        stage('Install Dependencies') {
            steps {
                dir('BMI-Calculator-Node') {
                    sh 'npm ci'
                }
            }
        }

        stage('Automated Tests') {
            steps {
                dir('BMI-Calculator-Node') {
                    sh 'npm test'
                }
            }
        }

        stage('Security Audit') {
            steps {
                dir('BMI-Calculator-Node') {
                    sh '''
                        npm audit --omit=dev --json > npm-audit-report.json || true
                        echo "Dependency security audit completed."
                    '''

                    archiveArtifacts artifacts: 'BMI-Calculator-Node/npm-audit-report.json',
                                     allowEmptyArchive: true
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('BMI-Calculator-Node') {
                    sh '''
                        docker build \
                          -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                          -t ${IMAGE_NAME}:latest .
                    '''
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                          -u "$DOCKER_USER" --password-stdin

                        docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                        docker push ${IMAGE_NAME}:latest

                        docker logout
                    '''
                }
            }
        }
    }
}

