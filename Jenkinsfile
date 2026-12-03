pipeline{
    
    agent { label "node" }
    
    stages{
        
        stage("Cloning the Code"){
            steps{
                echo "This is cloning the code"
                git url: "https://github.com/mayursureshnair/jenkins.git", branch:"main"
                echo "Cloning successful"
            }
        }
        
        stage("Building the Image"){
            steps{
                echo "This is building the code"
                sh "docker build -t flask-app:latest ."
            }
        }
        
        stage("Pushing the Image to Dockerhub"){
            steps{
                echo"Pushing the image to Dockerhub"
                withCredentials([usernamePassword(
                    'credentialsId':"DockerHubCred", 
                    passwordVariable:"DockerHUbPass", 
                    usernameVariable:"DockerHubUser")]){
                sh "docker login -u ${env.DockerHubUser} -p ${env.DockerHubPass} "
                sh "docker image tag flask-app:latest ${env.DockerHubUser}/flask-app:latest"
                sh "docker push ${env.DockerHubUser}/flask-app:latest"
                }
            }
        }
        
        stage("Deploying on EC2"){
            steps{
                echo"This is deploying the code"
                sh "docker compose up -d"
                echo "---- Deployed the application ----"
            }
        }
    }
}
