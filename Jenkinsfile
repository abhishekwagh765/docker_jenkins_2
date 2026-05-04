pipeline {
    agent any

    environment {
        DOCKER_USER = credentials('Docker-Credentials')
    }

    stages {

        stage('Build Image') {
            steps {
                sh 'docker build -t my_app .'
            }
        }

        stage('Tag Image') {
            steps {
                sh 'docker tag my_app mrsudo04/my_app:v2'
            }
        }

        stage('Push Image') {
            steps {
                sh '''
                docker login -u $DOCKER_USER_USR -p $DOCKER_USER_PSW
                docker push mrsudo04/my_app:v2
                '''
            }
        }
    }
}
