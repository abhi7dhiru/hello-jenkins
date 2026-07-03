pipeline {

    agent any

    stages {

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t hello-jenkins:latest .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker rm -f hello-jenkins || true
                docker run -d \
                    --name hello-jenkins \
                    hello-jenkins:latest
                '''
            }
        }
    }
}
