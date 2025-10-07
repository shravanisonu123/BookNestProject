pipeline {
  agent any

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build') {
      steps {
        // Windows: create dist folder and copy all files into it
        bat '''
          if exist dist rmdir /s /q dist
          mkdir dist
          xcopy /E /I /Y . dist\\
          if exist dist\\.git rmdir /s /q dist\\.git
        '''
      }
    }

    stage('Test') {
      steps {
        // simple test: ensure index.html exists
        bat '''
          if exist index.html (
            echo index.html found
          ) else (
            echo ERROR: index.html not found
            exit /b 1
          )
        '''
      }
    }

    stage('Archive') {
      steps {
        // archive the dist folder created in Build stage
        archiveArtifacts artifacts: 'dist/**', fingerprint: true
      }
    }
  }

  post {
    always {
      echo "Pipeline finished on ${env.NODE_NAME}"
    }
    success {
      echo "SUCCESS: Build and tests passed."
    }
    failure {
      echo "FAILURE: Check the Console Output."
    }
  }
}
