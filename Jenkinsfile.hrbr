


pipeline

{
  agent any

  environment {

       IMAGE_NAME = "nginx-cicd"
       HARBOR_URL = "10.0.0.41:8081"
       HARBOR_PROJECT = "nginx-proj"


    }

  stages {

     stage('Checkout scm')

     {
        steps {
         echo "Chcekout scm"
         checkout scm
       }
    }

      stage('verifying source code')
      {
          steps {
              sh ''' 
               echo "verifying source code"
               
               ls -l
               test -f dockerfile
               test -f nginx/html/index.html
               '''
          }
      }
      
      
      stage('Build docker image')
      
      {
          steps {
              echo "Building and tagging image"
              sh '''
              
              docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
              
              docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest
              '''
              
          }
          
      }
      
      
      stage('Verifying image')
      {
          steps {
              
              echo "verifyin"
              
              sh '''
              
              docker images
              docker image inspect ${IMAGE_NAME}:${BUILD_NUMBER}
              
              '''
          }
          
          
      }



      stage('harbor login')
      
      {
          steps {
              withCredentials([
                  usernamePassword(
                      credentialsId: 'harbor-admin',
                      usernameVariable: 'HARBOR_USERNAME',
                      passwordVariable: 'HARBOR_PASSWORD'
                      
                      
                      )
                  
                  
                  ]) {
                      sh '''
                      
                      echo "$HARBOR_PASSWORD"| docker login "$HARBOR_URL" -u "$HARBOR_USERNAME" --password-stdin
                '''
                }
          }
      }

    stage('tag image for harbor')

{
    steps 
    {
     sh '''   
     echo "tagging image"
     docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${HARBOR_URL}/${HARBOR_PROJECT}/${IMAGE_NAME}:${BUILD_NUMBER}
     docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${HARBOR_URL}/${HARBOR_PROJECT}/${IMAGE_NAME}:latest
     
     
        '''

     }
    
}


stage('push image')
{
    
    steps {
        
        sh '''
        docker push ${HARBOR_URL}/${HARBOR_PROJECT}/${IMAGE_NAME}:${BUILD_NUMBER}
         docker push ${HARBOR_URL}/${HARBOR_PROJECT}/${IMAGE_NAME}:latest
        
        '''
    }
}





stage("pull from harbor")
{
    steps {
        sh '''
        echo "pulling form harbor"
        
        docker pull ${HARBOR_URL}/${HARBOR_PROJECT}/${IMAGE_NAME}:${BUILD_NUMBER}
        
        docker images
        '''
    }
}

stage('deploy')

{
    steps {
        
        sh '''
        
        docker rm -f nginx-cicd-app || true 
        
        docker run -d --name nginx-cicd-app --restart unless-stopped -p 18087:80 ${HARBOR_URL}/${HARBOR_PROJECT}/${IMAGE_NAME}:${BUILD_NUMBER}
        '''
        
    }
}



 }


}

