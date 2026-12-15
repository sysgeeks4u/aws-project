//This is to implement CI CD & CD process
pipeline {
  agent any
   stages 
     {
     stage('Continuous Download')
     {
       steps
       {
         //Download Git source code url address
         git branch: 'main', url: 'https://github.com/sysgeeks4u/Maven-Tomcat.git'
       }
     }

     stage('Continuous Build')
     {
       steps
       {
         //To build executable application by using maven
         sh 'mvn package'
       }
     }
     
     stage('Continuous Delivery')
     {
       steps
       {
         //To deliver application on Test servers
         deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'admin_qaserver', path: '', url: 'http://172.31.47.141:8080')], contextPath: 'testapp', war: '**/*.war'
       }
     }

     stage('Continuous Testing')
     {
       steps
       {
         //To Download functional Testing jar file
         git branch: 'main', url: 'https://github.com/sysgeeks4u/Functional-Testing.git'

         //To test source code / bin code
         sh 'java -jar /var/lib/jenkins/workspace/Dec-Pipeline/testing.jar'
       }
     }

    stage('Continuous Deployment')
     {
       steps
       {
         //To Deploy application on live servers / prod servers
         deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'admin_prodserver', path: '', url: 'http://172.31.39.74:8080')], contextPath: 'prodapp', war: '**/*.war'
       }
     } 
  }
}
