**# Architecture:**

<img width="689" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/9703c014-fb11-4d10-956d-174961d1f36f">
                pic: https://www.jenkins.io

**# What is Jenkins Pipeline ?**

A Jenkins pipeline is a way to define your software delivery process as code. It allows you to script your entire build, test, and deployment process in a single file called a Jenkinsfile. This file contains all the stages, steps, and conditions needed to automate your CI/CD pipeline.

**# Why Jenkins Pipeline over Freestyle jobs ?**

**# 1. Code as Configuration:**

With Jenkins pipeline, your CI/CD process is defined as code, making it easier to version-control, review, and collaborate on changes. It's like writing a script for your deployment process, which gives you more control and flexibility.

**# 2. Reusability:**

Pipeline scripts can be reused across different projects, making it easy to standardize your CI/CD process across your organization. You can define common stages and steps once and use them in multiple pipelines.

**# 3. Visibility and Transparency:**

Jenkins pipeline provides better visibility into your entire CI/CD process. You can see the entire pipeline execution in a single view, including the status of each stage and step. This transparency makes it easier to troubleshoot issues and understand the flow of your builds.

**# 4. Pipeline as Code:** 

Jenkins pipeline allows you to treat your CI/CD process just like any other piece of code. You can use version control, code review, and automated testing practices to ensure the quality and reliability of your pipeline code.

**## Terminologies:**

**# 1. Pipeline:**

A pipeline in Jenkins is a series of stages and steps that define the entire software delivery process, from building and testing to deploying the application.

<img width="274" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/92d56109-5add-4f79-bbc5-2a3c65261dfa">


**# 2. Agent:**

An agent is a machine where pipeline stages are executed. It can be the Jenkins master or a separate agent node.

<img width="371" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/7c54c2ca-2ff8-49db-ba3f-a1719627ec0a">


**# 3. Stage:**

A stage represents a distinct phase or step in the pipeline, such as build, test, or deploy.

<img width="294" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/d7a67824-02aa-48c1-a501-6d809f695068">


**# 4. Step:**

A step is a single task or action performed within a stage. Steps can include shell commands, script execution, or Jenkins plugin calls.

<img width="301" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/f1eb6c0b-20c9-4930-b38a-0fd469492491">


**# 5. Pipeline as Code (Jenkinsfile):**

Pipeline as Code is the practice of defining your CI/CD pipeline in a script file, typically named Jenkinsfile, which is stored alongside your application code.

<img width="287" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/f952c799-a672-4360-b30b-42b1b174eb65">


**# 6. Parallel:**

The parallel directive allows you to execute multiple tasks concurrently within a stage.

<img width="317" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/3e4f41e6-a3f0-43fe-8d93-854996f44df6">



**# Required Plugin:**

Pipeline groovy lib

<img width="640" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/9f16fd98-42ae-452d-b0f2-308df5412c8d">



