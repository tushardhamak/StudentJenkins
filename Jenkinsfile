pipeline {
    agent any

    tools {
        maven 'maven'   // Use the Maven name you configured in Jenkins
        jdk 'jdk17'            // Use the JDK installation name in Jenkins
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
                sh "mvn clean package -DskipTests"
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

                // Stop previous running instance (Windows safe)
                bat '''
                echo Stopping old Spring Boot application...
                taskkill /F /IM java.exe || echo No running instance found
                '''

                // Run new JAR
                bat '''
                echo Starting new Spring Boot JAR...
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
