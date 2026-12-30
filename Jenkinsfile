pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/HIMA12383/DevOps-Project.git'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t my-devops-website:latest .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker rm -f my-website || true'
            }
        }

        stage('Deploy Website') {
            steps {
                sh 'docker run -d --name my-website -p 8080:80 --restart unless-stopped my-devops-website:latest'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                sh 'echo "Website deployment completed!"'
            }
        }
    }
}