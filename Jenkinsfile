pipeline {
    agent any

    tools {
        maven 'maven'      // Jenkins Maven installation name
        jdk 'jdk17'        // Jenkins JDK installation name
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Cloning Repository...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building with Maven...'
                bat "mvn clean package -DskipTests"
            }
        }

        stage('Archive JAR') {
            steps {
                echo 'Archiving the built JAR...'
                archiveArtifacts artifacts: '**/target/*.jar', fingerprint: true
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application...'

                // Stop previous instance
                bat '''
                echo Stopping old Spring Boot application...
                taskkill /F /IM java.exe || echo No running Java process
                '''

                // Start the new JAR
                bat '''
                echo Starting new Spring Boot application...
                java -jar target/*.jar
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline Completed Successfully!'
        }
        failure {
            echo 'Pipeline Failed!'
        }
    }
}
