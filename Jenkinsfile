pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9.0' // Make sure this matches your Jenkins Maven installation name
        jdk 'JDK-11' // Make sure this matches your Jenkins JDK installation name
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code from repository...'
                checkout scm
            }
        }
        
        stage('Build Plain Java') {
            steps {
                echo 'Building Plain Java Hello World...'
                dir('plain-java-hello') {
                    bat 'javac HelloWorld.java'
                    bat 'java HelloWorld'
                }
            }
        }
        
        stage('Build Maven Project') {
            steps {
                echo 'Building Maven project...'
                dir('demo-maven') {
                    bat 'mvn clean compile'
                }
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running tests...'
                dir('demo-maven') {
                    bat 'mvn test'
                }
            }
            post {
                always {
                    publishTestResults testResultsPattern: 'demo-maven/target/surefire-reports/*.xml'
                }
            }
        }
        
        stage('Package') {
            steps {
                echo 'Packaging applications...'
                dir('demo-maven') {
                    bat 'mvn package'
                }
            }
        }
        
        stage('Archive Artifacts') {
            steps {
                echo 'Archiving build artifacts...'
                archiveArtifacts artifacts: 'demo-maven/target/*.jar', fingerprint: true
                archiveArtifacts artifacts: 'plain-java-hello/*.class', fingerprint: true
            }
        }
    }
    
    post {
        always {
            echo 'Pipeline completed!'
            cleanWs()
        }
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}