pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/HIMA12383/DevOps-Project.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building My DevOps Website'
            }
        }

        stage('Success') {
            steps {
                echo 'My DevOps Pipeline completed successfully!'
            }
        }
    }
}