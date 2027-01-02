pipeline {
  agent any
  stages {
    stage('deploy start') {
      steps {
        slackSend message: "Deploy #${env.BUILD_NUMBER} Started"
      }
    }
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
    stage('send diff') {
      steps {
        lastChanges since: 'PREVIOUS_REVISION', format: 'SIDE', matching: 'LINE'
        slackSend message: "${env.JOB_NAME} #${env.BUILD_NUMBER} End\n<${env.BUILD_URL}last-changes/|변경 내역 보기>", color: 'good'
      }
    }
  }
}
