pipeline {
    agent any

    stages {

        stage('Checkout SCM') {
            steps {
                checkout scm
                echo 'Code checked out successfully'
            }
        }

        stage('Install Tools') {
            steps {
                sh '''
                    sudo apt-get update
                    sudo apt-get install -y nodejs npm
                    node --version
                    npm --version
                '''
                echo 'Node.js and npm installed successfully'
            }
        }

        stage('Install Nginx') {
            steps {
                sh '''
                    sudo apt-get install -y nginx
                    sudo systemctl enable nginx
                    sudo systemctl start nginx
                    sudo systemctl status nginx --no-pager
                '''
                echo 'Nginx installed and started successfully'
            }
        }

        stage('Check Project') {
            steps {
                sh '''
                    echo "Current workspace:"
                    pwd

                    echo "Project files:"
                    ls -la

                    echo "Finding package.json:"
                    find . -name package.json
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('React-Jenkins-App') {
                    sh 'npm install'
                }
                echo 'Dependencies installed successfully'
            }
        }

        stage('Build') {
            steps {
                dir('React-Jenkins-App') {
                    sh 'npm run build'
                }
                echo 'React application built successfully'
            }
        }

        stage('Deploy') {
            steps {
                dir('React-Jenkins-App') {
                    sh '''
                        sudo rm -rf /var/www/html/*
                        sudo cp -r dist/* /var/www/html/
                        sudo systemctl restart nginx
                    '''
                }
                echo 'React application deployed successfully'
            }
        }
    }
}