pipeline {
  agent any
  stages {
    stage('Validar') {
      steps {
        sh 'bash scripts/comprobacion.sh'
      }
    }
  }
  post {
    success { echo 'Web de estado validada' }
    failure { echo 'La validacion ha fallado. Revisa el registro' }
  }
}

