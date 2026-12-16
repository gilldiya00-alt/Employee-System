
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        COMPOSE_PROJECT_NAME = 'employee-system'
        SONAR_PROJECT_KEY = 'employee-system'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Prepare Environment') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'employee-system-env',
                        variable: 'ENV_FILE'
                    )
                ]) {
                    sh '''
                        set +x
                        cp "$ENV_FILE" .env.docker
                        chmod 600 .env.docker
                    '''
                }
            }
        }

        stage('Validate Docker Compose') {
            steps {
                sh 'docker compose config --quiet'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    script {
                        def scannerHome = tool 'SonarScanner'

                        sh """
                            "${scannerHome}/bin/sonar-scanner" \
                            -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                            -Dsonar.projectName=Employee-System \
                            -Dsonar.sources=main.py,src,frontend \
                            -Dsonar.exclusions=**/.venv/**,**/__pycache__/**,**/*.pyc \
                            -Dsonar.sourceEncoding=UTF-8
                        """
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker compose build app'
            }
        }

        stage('Application Validation') {
            steps {
                sh '''
                    docker compose run --rm --no-deps app \
                    python -m compileall -q main.py src
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh 'docker compose up -d'
            }
        }

        stage('Deployment Verification') {
            steps {
                sh '''
                    docker compose ps

                    for i in $(seq 1 12); do
                        if docker compose exec -T app python -c \
                        "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=5)" \
                        2>/dev/null; then
                            echo "Application health check passed!"
                            exit 0
                        fi

                        echo "Application not ready yet. Attempt $i/12"
                        sleep 5
                    done

                    echo "Application health check failed!"
                    docker compose logs --tail=50 app
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            sh 'rm -f .env.docker'
        }

        success {
            echo 'Employee System CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'Employee System CI/CD Pipeline failed. Check console output.'
        }
    }
}
