In this post we will see step by step procedure on how to connect GitHub with Jenkins using webhooks so that on every commit changes will be pushed to Jenkins for Continuous Integration and Continuous Delivery.

The integration between GitHub and Jenkins using webhooks works by sending HTTP POST requests from GitHub to the Jenkins server. Here's how it works in more detail:

**Setting Up Webhooks in GitHub:**

  When you configure a webhook in your GitHub repository, you provide a URL to which GitHub should send webhook payloads. This URL is typically the 
  Jenkins server's URL followed by /github-webhook/.

**GitHub Webhook Payload:**

  Whenever an event occurs in your GitHub repository (such as a push to a branch or a new pull request), GitHub generates a webhook payload containing 
  information about the event. This payload includes details such as the event type, the repository affected, and other relevant data.

**Sending HTTP POST Request:**

  GitHub sends an HTTP POST request to the webhook URL configured in your Jenkins server. This request contains the webhook payload as JSON data in the 
  request body.

**Jenkins Receives the Request:**

  Jenkins listens for incoming webhook requests on the /github-webhook/ endpoint. When Jenkins receives a webhook request from GitHub, it processes the 
  payload to determine the type of event that occurred (e.g., push, pull request, etc.).

**Triggering Jenkins Job:**

  Based on the event type and any configured triggers (such as "GitHub hook trigger for GITScm polling"), Jenkins triggers the appropriate job or 
  pipeline. This starts the build process in Jenkins, which can include tasks such as cloning the repository, building the code, running tests, and 
  deploying artifacts.

**## Steps:**

**# Install GitHub Plugin in Jenkins:**

   Go to your Jenkins dashboard.
   Click on "Manage Jenkins" -> "Manage Plugins".
   Go to the "Available" tab and search for "GitHub Plugin".
   Install the plugin and restart Jenkins if prompted.

**# Configure Jenkins Credentials for GitHub:**

  Go to "Manage Jenkins" -> "Manage Credentials".
  Click on "Global credentials (unrestricted)" -> "Add Credentials".
  Choose the appropriate credential type (e.g., Username with password or SSH key) and provide your GitHub credentials.
  Save the credentials.

**# Set Up Webhook in GitHub:**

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

In Jenkins server choose **GitHub hook trigger for GITScm polling** option.

<img width="388" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/db218c57-efcd-4289-90ec-d04edfe84049">


For more such content please subscribe to our Youtube Channel
[KloudBlogs Youtube](https://www.youtube.com/channel/UC20BeSrJP2LOrrfKbvxN8dQ)

<img width="821" height="260" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/354a0627-c6a3-4db6-be07-63da6218c017">
