pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Maven Build') {
      steps {
        dir('backend') {
          sh 'mvn clean package -DskipTests'
        }
      }
    }
    stage('Maven Test') {
      steps {
        dir('backend') {
          sh 'mvn test'
        }
      }
    }
  }
}
