pipeline {
    agent any

    tools {
        maven 'Maven3'
        jdk 'jdk-25'
    }
    stages {
        stage('SCM Synchronization') {
            steps {
                echo 'Fetching source code from GitHub'
                checkout scm
            }
        }

     stage('SonarQube Analysis') {
    steps {
        echo 'Starting SonarQube analysis'

        withSonarQubeEnv('SonarQube-Local') {
            bat '''
                mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar -Dsonar.projectKey=simple-calculator
            '''
        }
    }
}

        stage('Compilation & Automated Testing') {
            steps {
                echo 'Compiling and executing JUnit tests'
                bat 'mvn clean package'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube analysis'
                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn sonar:sonar'
                }
            }
        }
    }

    post {
        success {
            echo 'Build and SonarQube analysis completed!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
