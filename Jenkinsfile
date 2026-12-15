pipeline {
    agent any

    parameters {
        string(name: 'DOCKER_SERVER_IP', defaultValue: '', description: 'Private IP of the Docker EC2 instance. Leave empty to skip deployment.')
    }

    stages {
        // Jenkins downloads the code from GitHub automatically before these stages.

        stage('SonarQube Analysis') {
            steps {
                script {
                    // Name must match: Manage Jenkins > Tools > SonarQube Scanner
                    def scannerHome = tool 'SonarScanner'
                    // Name must match: Manage Jenkins > System > SonarQube servers
                    withSonarQubeEnv('SonarQube') {
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }

        stage('Deploy to Docker Server') {
            when {
                expression { return params.DOCKER_SERVER_IP?.trim() }
            }
            steps {
                // ID must match: Manage Jenkins > Credentials (SSH Username with private key)
                withCredentials([sshUserPrivateKey(credentialsId: 'docker-server-key', keyFileVariable: 'SSH_KEY', usernameVariable: 'SSH_USER')]) {
                    sh '''
                        set -e
                        SSH_OPTS="-i $SSH_KEY -o StrictHostKeyChecking=accept-new"
                        ssh $SSH_OPTS "$SSH_USER@$DOCKER_SERVER_IP" "mkdir -p website"
                        scp $SSH_OPTS Dockerfile index.html "$SSH_USER@$DOCKER_SERVER_IP:website/"
                        ssh $SSH_OPTS "$SSH_USER@$DOCKER_SERVER_IP" "cd website && sudo docker build -t my-website . && (sudo docker rm -f my-website || true) && sudo docker run -d --name my-website --restart unless-stopped -p 80:80 my-website"
                    '''
                }
            }
        }
    }

    post {
        success { echo 'Pipeline completed successfully.' }
        failure { echo 'Pipeline failed. Check the Console Output above.' }
    }
}
