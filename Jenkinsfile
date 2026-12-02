
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Clean') {
            steps {
                dir('backend') {
                    sh './mvnw clean'
                }
            }
        }

        stage('Compile') {
            steps {
                dir('backend') {
                    sh './mvnw compile'
                }
            }
        }

        stage('Unit Tests') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'mysql-db',
                    usernameVariable: 'DB_USERNAME',
                    passwordVariable: 'DB_PASSWORD'
                )]) {
                    dir('backend') {
                        sh './mvnw test'
                    }
                }
            }
        }

        stage('Package') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'mysql-db',
                    usernameVariable: 'DB_USERNAME',
                    passwordVariable: 'DB_PASSWORD'
                )]) {
                    dir('backend') {
                        sh './mvnw package'
                    }
                }
            }
        }

        stage('Archive JAR') {
            steps {
                archiveArtifacts artifacts: 'backend/target/*.jar',
                                 fingerprint: true
            }
        }
    }
}

