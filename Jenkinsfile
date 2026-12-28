pipeline {
    agent any

    stages {
        stage('Checkout Codeeee') {
            steps {
                echo "Cloning repository..."
                git branch: 'master', url: 'https://github.com/VivekTaware0505/HostelManagment1.git'
            }
        }

        stage('Set up JDK and Maven') {
            steps {
                echo "Setting up Java and Maven..."
                sh 'java -version'
                sh 'mvn -version'
            }
        }

        stage('Build with Maven') {
            steps {
                echo "Building project with Maven..."
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                echo "Deploying WAR to Tomcat EC2..."
                sshagent(['tomcat-ec2-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ubuntu@18.204.21.193 '
                            rm -rf /var/lib/tomcat10/webapps/hostel /var/lib/tomcat10/webapps/hostel.war
                        '
                        scp -o StrictHostKeyChecking=no target/*.war ubuntu@3.89.131.91:/var/lib/tomcat10/webapps/hostel.war
                    '''
                }
            }
        }
    }

    post {
        success {
            echo '✅ Build and deployment successful!'
        }
        failure {
            echo '❌ Build or deployment failed.'
        }
    }
}
