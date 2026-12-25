
pipeline {
    agent { label "dev" }

    stages {
        stage('Code') {
            steps {
                git url: 'https://github.com/Abhishekkryadav12/two-tier-devops.git',
                    branch: 'main'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t two-tier-flask-app .'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing is running...'
            }
        }
        
        
stage('push to docker hub') {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'dockerHubCreds',
            passwordVariable: 'dockerHubPass',
            usernameVariable: 'dockerHubUser'
        )]) {
            sh 'echo $dockerHubPass | docker login -u $dockerHubUser --password-stdin'
            sh 'docker image tag two-tier-flask-app:latest $dockerHubUser/two-tier-flask-app:latest'
            sh 'docker push $dockerHubUser/two-tier-flask-app:latest'
        }
    }
}


        stage('Deploy') {
            steps {
                sh 'docker compose up -d --build flask-app'
            }
        }
    }
}
