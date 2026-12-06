pipeline {
    agent any 

        triggers {
        githubPush()
    }

    stages {
        stage('Run Python Code') {
            steps {
                echo 'Running Python code....'
                sh 'python3 helloworld.py'
            }
        }

        stage ('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t my-python-app:${BUILD_NUMBER} .'
            }
        }

        stage ('List Docker Images') {
            steps {
                echo 'Listing Docker images...'
                sh 'docker images'
            }
        }

        stage ('Run Docker Container') {
            steps {
                echo 'Running Docker container...'
                sh 'docker run my-python-app:${BUILD_NUMBER}'
            }
        }

    }
}