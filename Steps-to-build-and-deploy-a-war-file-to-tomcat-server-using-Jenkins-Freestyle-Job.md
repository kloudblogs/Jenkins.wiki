**## Architecture:**

<img width="840"  height="230" alt="Github-Jenkins-Tomcat" src="https://github.com/kloudblogs/Jenkins/assets/166325087/8227181b-a5fe-423e-ad51-b710e0dbed3c">


## **Below are the steps to deploy a war file to tomcat using Jenkins Freestyle job.**

1. Make sure that your Jenkins and Tomcat servers are running.
2. Install **Deploy to container** plugin in the Jenkins.
3. Install **Git and Credentials** Plugin in Jenkins.
4. **Configure Jenkins Credentials**:
     Go to Jenkins dashboard -> Manage Jenkins -> Manage Credentials.
     Click on "Global credentials (unrestricted)" -> Add Credentials.
     Choose the appropriate credential type (e.g., Username with password) and provide the credentials required to access your Tomcat server.
     Save the credentials.
5. **Create Jenkins Freestyle Job**:
     Click on "New Item" on the Jenkins dashboard.
     Enter a name for your job (e.g., "Deploy to Tomcat") and select "Freestyle project".
     Click "OK" to create the job.
6. **Configure Source Code Management**:
     In the job configuration, under "Source Code Management", select "Git".
     Provide the URL of your GitHub repository (https://github.com/kloudblogs/Hello-World.git).
     Specify the branch to build (main).
6. **Configure Build Steps**:
     Add a build step to build your Java project and generate the WAR file. As our pom.xml inside a sub directory provide maven goals as below
     `-f spring-boot-hello-world/pom.xml clean install`
    
<img width="656" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/f21ebe7d-a16f-457f-be41-e3204b98517c">

7. **Add Post-Build Action to Deploy to Tomcat**:
     Scroll down to the "Post-build Actions" section.
     Click on "Add post-build action" and select "Deploy war/ear to a container".
     WAR/EAR files: **/*.war.
     Context path: /kloudblogs.
     Containers: Choose  "Tomcat 9.x" depending on your Tomcat version.
     Credentials: Select the credentials you configured earlier for authenticating with the Tomcat server.
     Tomcat URL: Enter the URL of your Tomcat server (e.g., `http://host:8080`) .
<img width="695" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/a14d69c9-dfeb-4d96-ad0e-f818112f504a">

8. If you getting permission denied error make sure to provide the ec2_usre or ubuntu user of your tomcat server to the tomcat installation directory. In this case our user is ubuntu and installation directory is /opt/tomcat10, so use below command 
   `sudo chown -R ubuntu:ubuntu /opt/tomcat10`

Please subscribe to our Youtube Channel for videos on Cloud Computing, DevOps etc. 
[KloudBlogs Youtube](https://www.youtube.com/channel/UC20BeSrJP2LOrrfKbvxN8dQ)


<img width="821" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/1f52603d-35d1-4444-b278-e623b67e8211">


