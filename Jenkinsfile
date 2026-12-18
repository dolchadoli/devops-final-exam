pipeline {
    agent any

    environment {
        SSH_OPTS = '-o StrictHostKeyChecking=accept-new -o BatchMode=yes'
        DEPLOY_USER = 'laborant'
    }

    options {
        disableConcurrentBuilds()
    }

    stages {
        stage('Install') {
            steps {
                sh 'node --version && npm --version'
                sh 'npm install'
            }
        }

        stage('Unit test') {
            steps {
                sh 'npm test'
            }
        }

        stage('Package') {
            steps {
                sh 'tar czf myapp.tgz index.js package.json node_modules myapp.service Dockerfile .dockerignore k8s.yaml'
                archiveArtifacts artifacts: 'myapp.tgz', fingerprint: true
            }
        }

        stage('Deploy to target (systemd)') {
            steps {
                sh '''
                    scp $SSH_OPTS myapp.tgz $DEPLOY_USER@target:/tmp/myapp.tgz
                    ssh $SSH_OPTS $DEPLOY_USER@target '
                        set -e
                        if ! node --version 2>/dev/null | grep -q "^v24"; then
                            curl -fsSL https://deb.nodesource.com/setup_24.x -o /tmp/nodesource_setup.sh
                            sudo bash /tmp/nodesource_setup.sh
                            sudo apt-get install -y nodejs
                        fi
                        sudo mkdir -p /opt/myapp
                        sudo tar xzf /tmp/myapp.tgz -C /opt/myapp
                        sudo chown -R laborant:laborant /opt/myapp
                        sudo cp /opt/myapp/myapp.service /etc/systemd/system/myapp.service
                        sudo systemctl daemon-reload
                        sudo systemctl enable myapp
                        sudo systemctl restart myapp
                        sleep 3
                        systemctl is-active myapp
                        curl -fsS http://localhost:4444/
                    '
                '''
            }
        }

        stage('Deploy to docker') {
            steps {
                sh '''
                    scp $SSH_OPTS myapp.tgz $DEPLOY_USER@docker:/tmp/myapp.tgz
                    ssh $SSH_OPTS $DEPLOY_USER@docker '
                        set -e
                        rm -rf /tmp/myapp && mkdir -p /tmp/myapp
                        tar xzf /tmp/myapp.tgz -C /tmp/myapp
                        cd /tmp/myapp
                        docker build -t myapp:latest -t myapp:'"$BUILD_NUMBER"' .
                        docker rm -f myapp 2>/dev/null || true
                        docker run -d --name myapp --restart unless-stopped -p 4444:4444 myapp:latest
                        sleep 3
                        curl -fsS http://localhost:4444/
                    '
                '''
            }
        }

        stage('Deploy to kubernetes') {
            steps {
                sh '''
                    # Ship the image built on the docker VM straight into k3s (no registry needed)
                    ssh $SSH_OPTS $DEPLOY_USER@docker 'docker save myapp:latest' \
                        | ssh $SSH_OPTS $DEPLOY_USER@kubernetes 'sudo k3s ctr images import -'
                    scp $SSH_OPTS k8s.yaml $DEPLOY_USER@kubernetes:/tmp/k8s.yaml
                    ssh $SSH_OPTS $DEPLOY_USER@kubernetes '
                        set -e
                        kubectl apply -f /tmp/k8s.yaml
                        kubectl rollout restart deployment/myapp
                        kubectl rollout status deployment/myapp --timeout=180s
                        kubectl get deploy,pods,svc,endpoints -l app=myapp -o wide
                    '
                '''
            }
        }
    }

    post {
        always {
            sh 'rm -f myapp.tgz'
        }
    }
}
