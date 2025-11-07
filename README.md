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


















 
 
#### 📂 Linkedin: https://www.linkedin.com/in/krinjal-matekar-1bb9b4320/


 
 

