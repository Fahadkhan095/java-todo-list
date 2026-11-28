
pipeline {
    agent any

    environment {
        APP_NAME = 'java-todolist'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Starting Java To-Do List pipeline'
                echo 'Source code is available in Jenkins workspace'
            }
        }

        stage('Compile Java') {
            steps {
                bat 'if not exist build mkdir build'
                bat 'javac -d build src\\ToDoList.java'
                echo 'Java compilation successful'
            }
        }

        stage('Verify Compilation') {
            steps {
                bat 'if not exist build\\todolist\\ToDoList.class exit /b 1'
                echo 'Compiled Java class verified'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t java-todolist:%BUILD_NUMBER% -t java-todolist:latest .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                bat 'docker image inspect java-todolist:latest'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Java application compiled and Docker image created!'
        }

        failure {
            echo 'FAILED: Check the Jenkins console output for errors.'
        }

        always {
            echo 'Jenkins pipeline execution finished.'
        }
    }
}
