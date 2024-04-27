**## Architecture:**

<img width="840"  height="230" alt="Github-Jenkins-Tomcat" src="https://github.com/kloudblogs/Jenkins/assets/166325087/8227181b-a5fe-423e-ad51-b710e0dbed3c">


## **Below are the steps to deploy a war file to tomcat using Jenkins Pipeline as Code.**

1. Make sure that your Jenkins and Tomcat servers are running.

2. Login to the Jenkins instance. Go to Manage Jenkins. Go to Plugins and in Available plugins search for SSH Agent and install it. This plugin is required for SSH into tomcat server.

<img width="875" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/4ce2361e-a896-4a23-bf08-2964934f23d7">

3. Also install another plugin Pipeline groovy lib. This is required for Pipeline 

<img width="640" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/9f16fd98-42ae-452d-b0f2-308df5412c8d">

4. Add a webhook in your repository . Follow https://github.com/kloudblogs/Jenkins/wiki/How-to-integrate-GitHub-repository-with-Jenkins-using-webhooks.

5. In Jenkins under Build Triggers section select GitHub hook trigger for GITScm polling.

<img width="905" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/aa93e24e-4a70-4235-b235-d57ec8b5a193">

