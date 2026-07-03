pipeline {

    agent any

    environment {
        DOCKER_IMAGE_NAME       = "rohitsharma/kartflow-app"
        DOCKER_MIGRATION_IMAGE  = "rohitsharma/kartflow-migration"
        IMAGE_TAG               = "${BUILD_NUMBER}"
        DOCKER_CREDENTIALS      = "dockerhub-creds"
        SONARQUBE_SERVER        = "sonar"
        GIT_REPO                = "https://github.com/yourusername/kartflow-devsecops-gitops.git"
        K8S_DEPLOYMENT_FILE     = "kubernetes/08-kartflow-deployment.yaml"
        SLACK_CHANNEL           = "#deployments"
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 45, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    stages {

        stage('Clean Workspace') {
            steps { deleteDir() }
        }

        stage('Checkout Code') {
            steps {
                git branch: 'main', url: "${GIT_REPO}"
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci --prefer-offline'
            }
        }

        stage('Lint & Unit Tests') {
            parallel {
                stage('Lint') {
                    steps { sh 'npm run lint || true' }
                }
                stage('Tests') {
                    steps { sh 'npm test -- --passWithNoTests || true' }
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'sonar'
                    withSonarQubeEnv('sonar') {
                        sh """
                        ${scannerHome}/bin/sonar-scanner \
                        -Dsonar.projectKey=kartflow \
                        -Dsonar.projectName=KartFlow \
                        -Dsonar.sources=src \
                        -Dsonar.exclusions=**/node_modules/**,**/.next/** \
                        -Dsonar.host.url=\$SONAR_HOST_URL \
                        -Dsonar.login=\$SONAR_AUTH_TOKEN
                        """
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: false
                }
            }
        }

        stage('Trivy Filesystem Scan') {
            steps {
                sh '''
                trivy fs . \
                  --severity HIGH,CRITICAL \
                  --exit-code 0 \
                  --no-progress \
                  --format table
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                docker build \
                  --build-arg BUILD_NUMBER=${IMAGE_TAG} \
                  -t ${DOCKER_IMAGE_NAME}:${IMAGE_TAG} \
                  -t ${DOCKER_IMAGE_NAME}:latest \
                  .
                """
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh """
                trivy image \
                  ${DOCKER_IMAGE_NAME}:${IMAGE_TAG} \
                  --severity HIGH,CRITICAL \
                  --exit-code 0 \
                  --no-progress
                """
            }
        }

        stage('Push to DockerHub') {
            steps {
                withDockerRegistry(credentialsId: "${DOCKER_CREDENTIALS}", url: '') {
                    sh """
                    docker push ${DOCKER_IMAGE_NAME}:${IMAGE_TAG}
                    docker push ${DOCKER_IMAGE_NAME}:latest
                    """
                }
            }
        }

        stage('Build & Push Migration Image') {
            steps {
                withDockerRegistry(credentialsId: "${DOCKER_CREDENTIALS}", url: '') {
                    sh """
                    docker build -f scripts/Dockerfile.migration \
                      -t ${DOCKER_MIGRATION_IMAGE}:${IMAGE_TAG} \
                      -t ${DOCKER_MIGRATION_IMAGE}:latest .
                    docker push ${DOCKER_MIGRATION_IMAGE}:${IMAGE_TAG}
                    docker push ${DOCKER_MIGRATION_IMAGE}:latest
                    """
                }
            }
        }

        stage('Update Kubernetes Manifest') {
            steps {
                sh """
                sed -i 's|image: ${DOCKER_IMAGE_NAME}:.*|image: ${DOCKER_IMAGE_NAME}:${IMAGE_TAG}|g' ${K8S_DEPLOYMENT_FILE}
                """
            }
        }

        stage('Commit & Push Manifest') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'github-credentials',
                    usernameVariable: 'GIT_USERNAME',
                    passwordVariable: 'GIT_PASSWORD'
                )]) {
                    sh """
                    git config user.email "ci@kartflow.io"
                    git config user.name "Jenkins CI"
                    git add ${K8S_DEPLOYMENT_FILE}
                    git diff --cached --quiet || git commit -m "ci: update image tag to ${IMAGE_TAG} [skip ci]"
                    git push https://\${GIT_USERNAME}:\${GIT_PASSWORD}@github.com/yourusername/kartflow-devsecops-gitops.git HEAD:main
                    """
                }
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline succeeded — KartFlow ${IMAGE_TAG} deployed."
        }
        failure {
            echo "❌ Pipeline failed — check logs above."
        }
        always {
            sh 'docker image prune -f || true'
        }
    }
}
