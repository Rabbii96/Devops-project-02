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



    stage('Build Docker Image') {
      steps {
        sh '''
          docker build -t $IMAGE_NAME -f html-web-app/Dockerfile html-web-app
        '''
      }
    }
    
    stage('Load Image into Minikube') {
  steps {
    sh '''
      minikube image load project02-web:multi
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
