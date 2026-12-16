pipeline {
    agent any

    environment {
        IMAGE_NAME = 'gokulnath8877/myapp'
        DOCKERHUB  = credentials('dockerhub-creds')   // creates DOCKERHUB_USR and DOCKERHUB_PSW
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$BUILD_NUMBER -t $IMAGE_NAME:latest .'
            }
        }

        stage('Login') {
            steps {
                sh 'echo $DOCKERHUB_PSW | docker login -u $DOCKERHUB_USR --password-stdin'
            }
        }

        stage('Push') {
            steps {
                sh 'docker push $IMAGE_NAME:$BUILD_NUMBER'
                sh 'docker push $IMAGE_NAME:latest'
            }
        }
    }

    post {
        always  { sh 'docker logout' }
        success { echo 'Image pushed successfully!' }
        failure { echo 'Build failed, check the console output.' }
    }
}