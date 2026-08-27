#!/usr/bin/env groovy

pipeline {
    agent any
    stages {
        stage('build app') {
            steps {
               script {
                   echo "building the application..."
               }
            }
        }
        stage('build image') {
            steps {
                script {
                    echo "building the docker image..."
                }
            }
        }
        stage('deploy') {
            environment {
                AWS_ACCESS_KEY_ID = credentials('jenkins_user_accessID')
                AWS_SECRET_ACCESS_KEY = credentials('jenkins_user_secrety')
            }
            steps {
                script {
                   echo 'deploying docker image...'
                   sh 'kubectl get nodes'
                }
            }
        }
    }
}