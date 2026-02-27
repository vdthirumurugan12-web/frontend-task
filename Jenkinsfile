pipeline {
    agent any

    environment {
        IMAGE_NAME = "vite-react-frontend"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/vdthirumurugan12-web/frontend-task.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build React App') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:latest ."
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker stop vite-react-frontend || true
                docker rm vite-react-frontend || true
                docker run -d -p 3000:80 --name vite-react-frontend vite-react-frontend:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'Frontend deployment successful'
        }

        failure {
            echo 'Frontend deployment failed'
        }
    }
}
