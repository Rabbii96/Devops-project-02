pipeline {
  agent any

  environment {
    IMAGE_NAME = "project02-web:multi"
    CHART_PATH = "podmanager"
  }

  stages {

    stage('Checkout') {
      steps {
        git branch: 'main',
            url: 'git@github.com:Rabbii96/Devops-project-02.git'
      }
    }

   stage('Use Minikube Docker') {
  steps {
    sh '''
      minikube -p minikube docker-env --shell=bash > minikube-env.sh
      source minikube-env.sh
      docker info
    '''
  }
}

    stage('Build Docker Image') {
      steps {
        sh '''
          docker build -t $IMAGE_NAME -f html-web-app/Dockerfile html-web-app
        '''
      }
    }

    stage('Deploy with Helm') {
      steps {
        sh '''
          helm upgrade --install podmanager $CHART_PATH
        '''
      }
    }
  }

  post {
    success {
      echo "✅ Project-02 deployed successfully!"
    }
    failure {
      echo "❌ Deployment failed!"
    }
  }
}
