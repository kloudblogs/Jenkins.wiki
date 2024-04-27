**## Architecture:**

<img width="840"  height="230" alt="Github-Jenkins-Tomcat" src="https://github.com/kloudblogs/Jenkins/assets/166325087/8227181b-a5fe-423e-ad51-b710e0dbed3c">


## **Below are the steps to deploy a war file to tomcat using Jenkins Pipeline as Code.**

1. Make sure that your Jenkins and Tomcat servers are running.

2. Login to the Jenkins instance. Go to Manage Jenkins. Go to Plugins and in Available plugins search for SSH Agent and install it. This plugin is required for SSH into tomcat server.

<img width="875" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/4ce2361e-a896-4a23-bf08-2964934f23d7">

3. Also install another plugin Pipeline groovy lib. This is required for Pipeline 

<img width="640" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/9f16fd98-42ae-452d-b0f2-308df5412c8d">

4. **# Set Up Webhook in GitHub:**

  Go to your GitHub repository.
  Navigate to "Settings" -> "Webhooks".
  Click on "Add webhook".
  In the "Payload URL" field, enter the URL of your Jenkins server followed by /github-webhook/ (e.g., http://your-jenkins-server/github-webhook/). 
  Don't forget the / at the end of this jenkins url
  Choose the content type as application/json.
  Select the events you want Jenkins to trigger builds for (e.g., "Pushes" or "Pull requests").
  Click "Add webhook" to save.

**## Settings:**

<img width="686" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/f0127ea6-8b46-481f-b003-9bf9471701dd">

**## Webhooks:**

<img width="608" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/a52cf3f7-b7a1-463c-8b15-39322d3e84c5">

**## Add Webhook**

<img width="608" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/fc2c2d61-9d82-45f1-9168-607d3a872c74">

**## Add Jenkins URL and Choose Content Type as Application/Json**

<img width="832" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/223e941b-8948-4678-bca4-848f19e6ca2c">

**## Choose  an event for which a webhook trigger is required**

<img width="585" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/8c9984d2-fbe4-4af4-a74c-ccf0e797fa5b">

**## Now verify if webhook is working fine:**

Click on your added webhook
<img width="847" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/d2eaa11d-d432-41c3-b334-b6e794516f0f">

If there is green tick on recent deliveries tab the connection is sucessful
<img width="884" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/d1a283d4-1747-4861-8d50-1085a7eaa6b2">

5. In Jenkins server choose **GitHub hook trigger for GITScm polling** option.

<img width="388" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/db218c57-efcd-4289-90ec-d04edfe84049">


6. Add the Jenkinsfile to root of the project directory in Github.

