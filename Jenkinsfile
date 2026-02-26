pipeline{
    agent any

    tools {
        maven 'Maven3'
    }

    stages {
        stage ('check') {
            steps{
                git 'https://github.com/ADirin/lectdemo_3009.git'
            }

        }

        stage ('build'){
            steps{
                bat 'mvn clean install'
            }
        }


        stage ('Report'){
            steps {
                bat 'mvn jacoco:report'
            }
        }



        stage('Publish Coverage Report') {
            steps {
                jacoco()
            }
        }




    }


}