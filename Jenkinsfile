
pipeline {
    agent any

    environment {
        APP_NAME = 'java-todolist'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Check Java') {
            steps {
                sh 'java -version'
                sh 'javac -version'
            }
        }

        stage('Compile Java') {
            steps {
                sh 'mkdir -p build'
                sh 'javac -d build src/ToDoList.java'
                echo 'Java compilation successful'
            }
        }

        stage('Verify Compilation') {
            steps {
                sh 'test -f build/todolist/ToDoList.class'
                echo 'Compiled Java class verified'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t java-todolist:latest .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh 'docker image inspect java-todolist:latest'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Java compiled and Docker image created!'
        }

        failure {
            echo 'FAILED: Check the Jenkins Console Output.'
        }

        always {
            echo 'Jenkins pipeline execution finished.'
        }
    }
}
