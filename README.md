# Python-App-Deployment
#### Successfully Deployed a Python Application Using Jenkins CI/CD Pipeline
I’m excited to share that I’ve successfully deployed my Python application using a fully automated CI/CD pipeline built with Jenkins, integrated with GitHub, and deployed on an AWS EC2 Ubuntu Server! 🚀
## Step 1️⃣: EC2 Instances Overview
Below is the screenshot of my AWS EC2 dashboard showing the instances used for this project.

![](./img/01.png)
**Explanation:**
- `jenkins` instance is used for CI/CD automation.
- `python-app` instance hosts the deployed Python web application.
- Both active instances are of type **t2.micro** in **us-east-1d** availability zone.
- The status checks show both are healthy and running properly.

### Step 2️⃣: Update Ubuntu Packages on EC2

After launching the EC2 instance, the next step is to update all system packages to make sure the environment is up-to-date.

Below is the screenshot showing the command execution inside the EC2 terminal.

![](./img/1st.png)
**Explanation:**
- Logged into the EC2 instance using SSH (`ubuntu@python`).
- Executed the command:  
  ```bash
  sudo apt update

### Step 3️⃣: Create and Activate Python Virtual Environment

After updating the system packages, the next step is to create an isolated Python environment for the project.  
This helps to manage dependencies separately without affecting the global Python installation.
 ![](./img/2.png)
 **Explanation:**
- Created a virtual environment using the command:  
  ```bash
  python3 -m venv myenv
Activated the environment using:
```bash
source myenv/bin/activate
```

### Step 4️⃣: Clone the Project Repository and Run the Application

After setting up the environment and installing dependencies, the next step is to clone your project from GitHub and start the Python application.


 ![](./img/5.png)


 **Explanation:**
- Cloned the project repository from GitHub using:
  ```bash
  git clone https://github.com/iamkrinjal/python-app.git
  ````

### 🚀 Stage 5: Install & Run App

In this stage, Jenkins connects to the remote EC2 Ubuntu server and performs all the steps required to set up and run the Python application.

🔧 Purpose

To install the necessary dependencies, create a virtual environment, and start the Python app on the server.
![](./img/6.png)

### ⚙️ Step-by-Step Explanation

#### 1. Connect to Remote Server
 Jenkins uses the saved SSH credentials to log in to the EC2 instance securely.

#### 2. Update Package List
```bash
sudo apt update
`````
Updates the list of available packages to ensure you get the latest versions.

#### 3. Install Python Dependencies
```bash
sudo apt install -y python3-venv python3-pip
``````
Installs Python virtual environment (venv) and pip (Python package manager).



#### 4. Create Virtual Environment
```bash
python3 -m venv venv
`````
 Creates an isolated Python environment for your application.

#### 5. Activate Virtual Environment
```bash

source venv/bin/activate
``````

Activates the virtual environment to install dependencies locally.

#### 6. Install Project Requirements
```bash

pip install -r requirements.txt
``````
Installs all dependencies listed in your requirements.txt file.

#### 7.Run the Python Application
```bash
python3 app.py
`````

Starts your Python application.

### Stage 6: Create a New Jenkins Pipeline Project
#### 🖥️ Steps to Create the Pipeline:

1. Open Jenkins Dashboard

~ Go to your Jenkins URL in the browser.
Example: http://<>:8080

2. Click on “New Item” from the left sidebar.

3. Enter a Project Name :

~ Example: python-app-deploy

4. Select “Pipeline” as the project type.

~ Pipelines are used for automating build and deployment steps through a scripted Jenkinsfile.

5. Click on “OK” to proceed.

6. Scroll Down to the Pipeline Section → Definition: "Pipeline script from SCM"

~ This option allows Jenkins to pull the Jenkinsfile directly from your GitHub repository.

~Choose:

i. SCM: Git

ii. Repository URL: https://github.com/iamkrinjal/python-app-deployment.git

iii.Branch: */main

7. Save and Apply.
![](./img/8%20(2).png)
![](./img/8.png)

### 🏁 Stage 6: Final Output – Successful Deployment

Once all Jenkins pipeline stages are completed successfully, the Python application is automatically deployed on the AWS EC2 instance and becomes accessible through the web browser.
![](./img/10.png)

#### 🧠 Explanation

1. Jenkins pulled the latest code from GitHub automatically.

2. The CI/CD pipeline built, deployed, and run the Python app on the EC2 server.

3. Webhook integration ensures any new code push in GitHub triggers Jenkins for auto-deployment.

### 🎯 Result:
The app is successfully deployed on the AWS EC2 server using a fully automated Jenkins CI/CD pipeline integrated with GitHub Webhooks.




#### 📂 Linkedin: https://www.linkedin.com/in/krinjal-matekar-1bb9b4320/


 
 

