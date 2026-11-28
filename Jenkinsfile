pipeline {
    agent any

    stages {

        stage('Maven Package') {
            steps {
                dir('backend') {
                    sh 'mvn package -DskipTests'
                }
            }
        }

        stage('Maven Test') {
            steps {
                dir('backend') {
                    sh 'mvn test'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    sh 'mvn sonar:sonar'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t ghadaaomry/backend:1.0.0 backend'
            }
        }

        stage('Docker Push') {
            steps {
                sh 'docker push ghadaaomry/backend:1.0.0'
            }
        }
    }
}
