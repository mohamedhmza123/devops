pipeline {
    agent any
  environment{
    DOCKER_IMAGE = 'mohamedhmza123/my-project:latest'
  }
stages {
    stage('Docker Login') {
        steps {
            script {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DOCKERHUB_USERNAME', passwordVariable: 'DOCKERHUB_PASSWORD')]) {
                    sh "echo $DOCKERHUB_PASSWORD | docker login -u $DOCKERHUB_USERNAME --password-stdin"
                }
               }
        

        }
    }      
    stage('Checkout Code') {
        steps {
            git branch: 'main', url: 'https://github.com/mohamedhmza123/devops.git'
        }
    }
    stage('test playbook') {
        steps {
            echo 'Running Ansible syntax check...'
            sh 'ansible-playbook -i inventory ansible-playbook.yml --syntax-check'
        }
    }
    stage('Deploy to Host') {
        steps {
            echo 'Executing Ansible deployment playbook...'
            sh 'ansible-playbook -i inventory ansible-playbook.yml'
        }
    }

}
}
