pipeline {
    agent {
        label 'Slave'
    }

    tools {
        maven 'Maven'
    }

    stages {
        stage('Fetch Code from GitHub') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/VivekTaware0505/HostelManagment1.git'
            }
        }

        stage('Build the Code') {
            steps {
                sh 'mvn clean package'
            }
        }
    }

    post {
        success {
            echo 'Build Successful! WAR file generated.'
        }
        failure {
            echo 'Build Failed! Check Console Output.'
        }
    }
}
