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
                    withSonarQubeEnv('sonarqube') {
                        sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar -Dsonar.projectKey=Ghadaomry-AppGestionDesProjets -Dsonar.token=$SONAR_AUTH_TOKEN'
                    }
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
