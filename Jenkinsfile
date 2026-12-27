pipeline{
    agent any

    stages{
        stage('Checkout SCM'){
            checkout scm
            echo "Code checked out successfully"
        }
        stage('Install Tools'){
            sh "sudo apt update"
            sh "sudo apt install nodejs npm nginx-y"
            echo "Nodejs and npm installed successfully"
        }

        stage('Install Dependencies'){
            sh "npm install"
            echo "Dependencies installed successfully"
    }
    stage('Bulid'){
            sh "npm run bulid"
            echo "Build successfully"
}
stage('Deploy'){
            sh "sudo cp -r dist/* /var/www/html/"
            sh "sudo systemctl restart mginx"
            echo "Deployment successfully"
}
}
}