pipeline {
    agent any

    stages {
        stage('Clone Code for jenkins pipeline') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/chauhangaurav192/jenkins-test.git'
            }
        }
    }
}