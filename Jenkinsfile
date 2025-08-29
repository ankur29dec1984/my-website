pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/ankur29dec1984/my-website.git'
            }
        }

        stage('Deploy to EC2') {
            steps {
                sshagent (credentials: ['ec2-key']) {
                    sh '''
                    # Ensure Apache is installed & running
                    ssh -o StrictHostKeyChecking=no ec2-user@54.82.183.33 "sudo yum install -y httpd && sudo systemctl enable httpd && sudo systemctl start httpd"

                    # Copy website files to EC2
                    scp -o StrictHostKeyChecking=no -r * ec2-user@54.82.183.33:/tmp/

                    # Move files to Apache web root
                    ssh -o StrictHostKeyChecking=no ec2-user@54.82.183.33 "sudo mv /tmp/* /var/www/html/"
                    '''
                }
            }
        }
    }
}
