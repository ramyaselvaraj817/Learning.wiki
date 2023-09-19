Creating a complete CI/CD pipeline for a React project using Jenkins and automating the build and deploy process with Git involves several steps. Below, I'll provide a step-by-step guide along with a sample `Jenkinsfile` for reference.

### Prerequisites:

- A Jenkins server set up and running.
- A Git repository containing your React application code.
- A web server or hosting platform where you can deploy your React app.

### Step 1: Set Up a Jenkins Pipeline Job

1. Log in to your Jenkins server.

2. Click on "New Item" to create a new Jenkins job.

3. Enter a name for your job (e.g., "React CI/CD") and choose "Pipeline" as the job type. Click "OK."

### Step 2: Configure Your Jenkins Pipeline

4. In the pipeline configuration:

   - Under "Pipeline," select "Pipeline script from SCM" as the definition.
   - Choose your version control system (e.g., Git).
   - Provide the repository URL and credentials (if needed).
   - Specify the branch to build (e.g., `main`).

### Step 3: Define the Jenkinsfile

5. In your React project repository, create a `Jenkinsfile` at the root. This file defines the stages of your CI/CD pipeline. Here's a sample `Jenkinsfile`:

```groovy
pipeline {
    agent any
    environment {
        // Define environment variables (e.g., for deployment)
        DEPLOY_SERVER = 'your-server'
        DEPLOY_PATH = '/path/to/your-app'
    }
    stages {
        stage('Checkout') {
            steps {
                // Checkout code from version control (e.g., Git)
                checkout scm
            }
        }
        stage('Build') {
            steps {
                // Install dependencies and build the React app
                sh 'npm install'
                sh 'npm run build'
            }
        }
        stage('Deploy') {
            when {
                // Specify when to deploy (e.g., on changes to the 'main' branch)
                expression { currentBuild.rawBuild.changeSets.any { it.branch == 'origin/main' } }
            }
            steps {
                // Deploy the built React app to your server
                sh "rsync -avz --delete build/ ${env.DEPLOY_SERVER}:${env.DEPLOY_PATH}"
            }
        }
    }
}
```

This `Jenkinsfile` includes three stages:

- **Checkout**: Checks out the code from the version control system.
- **Build**: Installs dependencies and builds the React app.
- **Deploy**: Deploys the built app to a remote server using `rsync`. It deploys only when changes are pushed to the `main` branch.

### Step 4: Configure Webhooks

6. In your Git repository, configure a webhook to trigger the Jenkins pipeline when code changes are pushed. The webhook URL should point to your Jenkins server's webhook endpoint, typically in the format `http://your-jenkins-server/github-webhook/`.

### Step 5: Run the Pipeline

7. Save the pipeline configuration.

8. Push code changes to your Git repository, and the webhook should automatically trigger the Jenkins pipeline.

### Step 6: Monitor and Review

9. Monitor the Jenkins job's console output for build and deployment status.

10. Review the deployed React application on your server to ensure that everything is working as expected.

By following these steps and customizing the `Jenkinsfile` to fit your project's needs, you can automate the build and deployment of your React application using Jenkins and Git. This CI/CD setup ensures that your application is automatically built and deployed whenever changes are pushed to the specified branch, streamlining your development and release process.