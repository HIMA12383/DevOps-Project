pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building My DevOps Website'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t my-devops-website:${BUILD_NUMBER} -t my-devops-website:latest .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh 'docker images my-devops-website'
            }
        }

        stage('Success') {
            steps {
                echo 'Docker Image Build Completed Successfully!'
            }
        }
    }
}