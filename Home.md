Welcome to the devops-automation wiki!
Devops Project | Jenkins | Git | Maven | Docker | CICD | 


Real-time End to End DevOps CI/CD Project
Prerequisites:
1. jenkins setup 
* t2 small ubuntu 20.04 .docker installed
2. Docker server
 3. Maven Installed

1. Application Overview 
2. Git use cases  
3. Jenkins Job Creation 
4. Maven UNIT TEST 
5. Maven Integration TEST 
6. Maven Building jar/War files
 7. jenkins pipeline stage
 8. jenkins pipeline shell commands to docker build image 
9. jenkins push to docker hub 
10. jenkins plugins -- dashboard , docker , kubernetes , deploy to container , maven 
11. docker variable declaration -- docker hub password & username 
12. push to latest image in docker hub  
13. Docker Image Push
 14. Error Debugging 
15. DockerFile
16. Docker Image Build

Installation
•	Jenkins
•	Maven
•	Docker
•	Git



Setting up your environment:
1.	Install the [Docker Pipelines plugin](https://docs.cloudbees.com/docs/admin-resources/latest/plugins/docker-workflow) on Jenkins:
Manage Jenkins → Manage Plugins
Search Docker Pipelines, build pipeline, pipeline timeline,  dashboard for blue ocean,Dashboard view,  environment dashboard, maven integration, deploy to container, docker,
, click on Install without restart and wait until it is done.
 
2.	Add Credentials.
In Jenkins you have to add a new credential with your Docker Hub account details. Go to Credentials → Global → Add credentials and fill out the form with your username and password. 
 






3.	Create your Jenkins pipeline.
Now, we will create our Pipeline then type the name you want for this Pipeline project and then click OK.

 



4 You have to add github credentials and give your github repository url. And save and apply it. Here you have to write your dockerfile for your project. It will be based on your application properties.
 



5.And for running jenkins pipeline here we will write a jenkinsfile 
which defines the pipeline. Please note you need to modify the jenkinsfile according to your details.


 




Now we are ready to run the Pipeline and check the output if an error is present on any stage during the run.
Go to your Pipeline project on Jenkins and click on Build Now to run manually. You should get a sequential output of the different stages similar to this one

output

 







 


You can also see console output:    
 
        
If everything is fine, you can check your Docker Hub repository for a new image tagged with the Jenkins build version matching with your Docker Hub registry:
 


project pipeline

pipeline {
    agent any
    tools{
        maven 'maven'
    }
    stages {
        stage('Cloning Git') {
            steps {
                git([url: 'https://github.com/javeed1111/devops-automation.git', branch: 'main'])
            }
        }
        stage('Build Maven'){
            steps{
                checkout([$class: 'GitSCM', branches: [[name: '*/main']], extensions: [], userRemoteConfigs: [[url: 'https://github.com/javeed1111/devops-automation.git']]])
                sh 'mvn clean install'
            }
        }
        stage('Build docker image'){
            steps{
                script{
                sh 'docker build -t javeed1111/kubernetes:latest .'
                }
            }
        }  
        stage('docker login') {
            steps{
                script {
                    withCredentials([string(credentialsId: 'javeed1111', variable: 'dockerhubpwd')]) {
                    sh 'docker login -u javeed1111 -p ${dockerhubpwd}'
} 
                    sh 'docker push  javeed1111/kubernetes:latest'
                }
            }
            
        }
    }
    post {
		always {
			sh 'docker logout'
		}
	}

}


commands used

    1  apt-get update
    3  systemctl restart jenkins
    4  sudo apt-get install maven git -y
    5  docker login
    6  sudo apt update
    7  sudo apt install docker.io
    8  docker ––version
    9  docker --version
   10  sudo systemctl start docker
   11  sudo systemctl status docker
   12  docker login
   13  apt-get update
   14  docker ps -a
   15  sudo groupadd docker
   16  sudo usermod -aG docker $USER
   17  newgrp docker
   18  sudo chown root:docker /var/run/docker.sock
   19  udo chown "$USER":"$USER" /home/"$USER"/.docker -R
   20  sudo chmod g+rwx "$HOME/.docker" -R
   21  sudo chown root:docker /var/run/docker.sock
   22  docker --help
   23  docker create javeed
   24  docker container create -i -t --name mycontainer alpine
   25  6d8af538ec541dd581ebc2a24153a28329acb5268abe5ef868c1f1a261221752
   26  docker container start --attach -i mycontainer
   27  docker container create -i -t --name javeed121
   28  docker container create -i -t --name mycon alpine
   29  docker run -it --name mycon2 alpine
   30  docker ps
   31  docker ps -a
   32  cd /var/run/
   33  cd docker.sock
   34  nano docker.sock
   35  cd user/
   36  ll
   37  cd
   38  sudo usermod -a -G docker jenkins
   39  exit
   40  cd /var/lib/jenkins/workspace/project-cicd/target
   41  ll
   42  cd kubernetes.jar
   43  cd
   44  sudo docker ps
   45  sudo usermod -a -G docker $USER
   46  log out
   47  sudo logout
   48  cd /var/run/docker.sock
   49  cd /var/run/
   50  ll
   51  cd docker.sock
   52  nano docker
   53  nano docker.sock