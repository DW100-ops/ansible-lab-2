pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com'
            }
        }
        stage('Validate') {
            steps {
                sh 'ansible-playbook --syntax-check playbooks/site.yml'
            }
        }
        stage('Deploy') {
            steps {
                sh 'ansible-playbook playbooks/site.yml'
            }
        }
    }
}
