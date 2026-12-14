
pipeline {
    agent any

    stages {
        stage('Docker Diagnosis') {
            steps {
                sh '''
                    echo "=== DOCKER VERSION ==="
                    docker --version

                    echo "=== DOCKER CONNECTION ==="
                    docker ps
                '''
            }
        }

        stage('Deploy BMI Calculator') {
            steps {
                sh '''
                    echo "=== REMOVE OLD CONTAINER ==="
                    docker rm -f bmi-calculator-container || true

                    echo "=== DEPLOY BMI CALCULATOR ==="
                    docker run -d \
                        --name bmi-calculator-container \
                        --restart unless-stopped \
                        -p 3001:3000 \
                        bmi-calculator:v1
                '''
            }
        }

        stage('Verify') {
            steps {
                sh '''
                    echo "=== RUNNING CONTAINERS ==="
                    docker ps
                '''
            }
        }
    }
}
