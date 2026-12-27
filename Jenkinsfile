pipeline{
    agent any

    stages{
        stage('Checkout SCM'){
            steps{ checkout scm
            echo "Code checked out successfully"
        }
        }
        stage('Install Tools'){
            steps{ sh "sudo apt update"
            sh "sudo apt install nodejs npm nginx -y"
            echo "Nodejs and npm installed successfully"
        }
        }

        stage('Install Dependencies') {
    steps {
        dir('React-Jenkins-App') {
            sh 'npm install'
        }
    }
}
        }
    stage('Build') {
    steps {
        dir('React-Jenkins-App') {
            sh 'npm run build'
        }
    }
}
stage('Deploy'){
            steps{ sh "sudo cp -r dist/* /var/www/html/"
            sh "sudo systemctl restart mginx"
            echo "Deployment successfully"
}
}
}
