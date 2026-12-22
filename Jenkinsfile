       pipeline {
    agent any

    environment {
        IMAGE_NAME = "hostelmanagement1"
    }

    stages {

        stage('Checkout Code') {
            steps {
                echo "Cloning repository..."
                git branch: 'master', url: 'https://github.com'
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

        stage('Run Unit Tests') {
            steps {
                echo "Running unit tests..."
                sh 'mvn test'
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                echo "Deploying WAR to Tomcat EC2..."
                sshagent(['tomcat-ec2-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ubuntu@<TOMCAT-EC2-PUBLIC-IP> '
                            rm -rf /var/lib/tomcat10/webapps/hostel /var/lib/tomcat10/webapps/hostel.war
                        '
                        scp -o StrictHostKeyChecking=no target/*.war ubuntu@<TOMCAT-EC2-PUBLIC-IP>:/var/lib/tomcat10/webapps/hostel.war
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
