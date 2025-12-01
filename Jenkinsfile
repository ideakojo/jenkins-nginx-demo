pipeline {
  agent any

  stages {
    stage('Pull Nginx') {
      steps {
        sh 'docker pull nginx'
      }
    }

    stage('Build Image') {
      steps {
        sh 'docker build -t kojo-nginx-demo .'
      }
    }

    stage('Run Container') {
      steps {
        sh '''
          docker rm -f kojo-nginx-demo || true
          docker run -d -p 8081:80 --name kojo-nginx-demo kojo-nginx-demo
        '''
      }
    }
  }
}
