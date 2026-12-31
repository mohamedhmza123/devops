pipeline {
    agent any
  environment{
    DOCKER_IMAGE = 'mohamedhmza123/myimage-task:latest'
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
     stage('Build Docker Image') {
        steps {
            echo 'Building Docker image...'
            sh 'docker build -t $DOCKER_IMAGE .'
        }
     }
}
       stage('Push Docker Image') {
        steps {
            echo 'Pushing Docker image to Docker Hub...'
            sh 'docker push $DOCKER_IMAGE'
        } 
    stage('test playbook') {
        steps {
            echo 'Running Ansible syntax check...'
            sh 'ansible-playbook -i inventory ansible.yml --syntax-check'
        }
    }
    stage('Deploy to Host') {
        steps {
            echo 'Executing Ansible deployment playbook...'
            sh 'ansible-playbook -i inventory ansible.yml'
        }
    }

}
post {
    success {
        echo 'Pipeline completed successfully! The container has been built and deployed.'
    }
    failure {
        echo 'Pipeline failed. Please check the logs for errors.'
    }
    always {
       sh 'docker logout || docker logout'
    }
}
}

