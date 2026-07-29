pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t website:v1 .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker stop website || true
                docker rm website || true

                docker run -d \
                --name website \
                -p 80:80 \
                website:v1
                '''
            }
        }
    }
}