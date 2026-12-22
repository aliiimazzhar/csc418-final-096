pipeline {
    agent any

    environment {
        IMAGE_NAME = 'shopcalc-96'
        CONTAINER_NAME = 'shopcalc-96'
        APP_PORT = '8096'
        REG_NO = 'FA23-BSE-096'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn -B compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B -DskipTests package'
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} ."
            }
        }

        stage('Approve') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: "Deploy ${IMAGE_NAME}:${BUILD_NUMBER} to port ${APP_PORT}?"
                }
            }
        }

        stage('Deploy') {
            steps {
                sh """
                    docker rm -f ${CONTAINER_NAME} || true
                    docker run -d --name ${CONTAINER_NAME} \
                        -p ${APP_PORT}:8080 \
                        -e REG_NO=${REG_NO} \
                        ${IMAGE_NAME}:${BUILD_NUMBER}
                """
            }
        }

        stage('Smoke Test') {
            steps {
                sh """
                    sleep 3
                    R1=\$(curl -sf http://localhost:${APP_PORT}/score?x=5)
                    R2=\$(curl -sf http://localhost:${APP_PORT}/score?x=10)
                    echo "score(5)=\$R1, score(10)=\$R2"
                    if [ "\$R1" != "45" ] || [ "\$R2" != "85" ]; then
                        echo "Smoke test FAILED!"
                        exit 1
                    fi
                    echo "Smoke test PASSED!"
                """
            }
        }
    }

    post {
        success {
            echo "Pipeline SUCCEEDED for ${IMAGE_NAME}:${BUILD_NUMBER}"
        }
        failure {
            echo "Pipeline FAILED for ${IMAGE_NAME}:${BUILD_NUMBER}"
        }
        always {
            sh 'docker image prune -f'
        }
    }
}
