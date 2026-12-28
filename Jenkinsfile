
pipeline {
    agent {
        label 'agent-node'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    echo "Deploying application..."

                    docker compose down
                    
                    docker rm -f rabbitmq backend-container chat-app1 || true

                    docker compose up -d --build
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    docker compose ps
                '''
            }
        }
    }
}

