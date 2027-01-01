pipeline {
  agent any
  stages {
    stage('git pull') {
      steps {
        // https://github.com/rudans601/gitops will replace by sed command before RUN
        git url: 'https://github.com/rudans601/gitops', branch: 'main'
      }
    }
    stage('k8s deploy'){
      steps {
        withKubeConfig([credentialsId: 'k8s-auth', serverUrl: 'https://192.168.1.10:6443']) {
          sh 'kubectl apply -f deployment.yaml'
        }
      }
    }
  }
}
