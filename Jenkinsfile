pipeline {
    agent none 
  
    stages {
        stage('Fetch Code from GitHub') {
            agent {
                label 'master'
            }
            steps {
                git branch: 'master',
                    url: 'https://github.com/VivekTaware0505/HostelManagment1.git'
            }
        }

        
        stage('Build the Code') {
            agent {
                label 'Slave'
            }
              tools {
                 maven 'Maven'
            }
           steps {
                git branch: 'master',
                    url: 'https://github.com/VivekTaware0505/HostelManagment1.git'

                sh 'mvn clean package'
            }
        }
    }

    post {
        success {
            echo 'Build Successful!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! WAR file generated.'
        }
        failure {
            echo 'Build Failed! Check Console Output.'
        }
    }
}


