

pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }
stage('Check Maven') {
    steps {
        bat 'echo %MAVEN_HOME%'
        bat 'where mvn'
        bat 'mvn -version'
        bat 'java -version'
    }
}

        stage('Success') {
            steps {
                echo 'Build completed successfully!'
            }
        }
    }
}
