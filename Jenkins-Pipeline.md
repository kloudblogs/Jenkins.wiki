Architecture:

<img width="689" alt="image" src="https://github.com/kloudblogs/Jenkins/assets/166325087/9703c014-fb11-4d10-956d-174961d1f36f">


**# What is Jenkins Pipeline ?**

A Jenkins pipeline is a way to define your software delivery process as code. It allows you to script your entire build, test, and deployment process in a single file called a Jenkinsfile. This file contains all the stages, steps, and conditions needed to automate your CI/CD pipeline.

**# Why Jenkins Pipeline over Freestyle jobs for a few reasons ?**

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

`pipeline {`
    `agent any`
    `stages {`
        `stage('Build') {`
            `steps {`
                `// Build steps go here`
            `}`
        `}`
        `stage('Test') {`
            `steps {`
                `// Test steps go here`
            `}`
        `}`
        `stage('Deploy') {`
            `steps {`
                `// Deployment steps go here`
            `}`
        `}`
    `}`
`}`

**# 2. Agent:**

An agent is a machine where pipeline stages are executed. It can be the Jenkins master or a separate agent node.

> pipeline {
>     agent {
>         label 'linux' // Execute pipeline on a Linux agent
>     }
>     // Pipeline stages go here
> }

**# 3. Stage:**

A stage represents a distinct phase or step in the pipeline, such as build, test, or deploy.

`_pipeline {_`
    `_agent any_`
    `_stages {_`
        `_stage('Build') {_`
            `_steps {_`
                `_// Build steps go here_`
            `_}_`
        `_}_`
        `_stage('Test') {_`
            `_steps {_`
                `_// Test steps go here_`
            `_}_`
        `_}_`
    `_}_`
`_}_`

**# 4. Step:**

A step is a single task or action performed within a stage. Steps can include shell commands, script execution, or Jenkins plugin calls.
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean install' // Build the project using Maven
            }
        }
    }
}

**# 5. Pipeline as Code (Jenkinsfile):**

Pipeline as Code is the practice of defining your CI/CD pipeline in a script file, typically named Jenkinsfile, which is stored alongside your application code.

// Jenkinsfile
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                // Build steps go here
            }
        }
        stage('Test') {
            steps {
                // Test steps go here
            }
        }
    }
}

**# 6. Parallel:**

The parallel directive allows you to execute multiple tasks concurrently within a stage.

pipeline {
    agent any
    stages {
        stage('Parallel Tests') {
            parallel {
                stage('Test A') {
                    steps {
                        // Test A steps go here
                    }
                }
                stage('Test B') {
                    steps {
                        // Test B steps go here
                    }
                }
            }
        }
    }
}

