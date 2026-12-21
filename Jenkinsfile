pipeline{
  agent any
  stages{
    stage('Checkout'){
      steps{
        checkout scm
      }
    }
   stage('Build'){
     steps{
       echo 'checking python application'
       bat '"C:\\Users\\sujan\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m py_compile app.py'
     }
   }
    stage('Test'){
      steps{
        echo 'Executing automated test'
        bat '"C:\\Users\\sujan\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m unittest app'
      }
    }
    stage('Run Application'){
      steps{
        bat '"C:\\Users\\sujan\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
      }
    }
  }
  posts{
    success{
      echo 'CI integration is successfull'
    }
    failure{
      echo 'CI integration failed'
    }
  }
}
