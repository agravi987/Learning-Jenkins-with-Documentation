# Jenkins Installation Guide

This guide provides step-by-step instructions to install Jenkins on an Ubuntu EC2 instance.

## 🚀 Step 1 — Launch EC2 Instance

1. Go to the **Amazon Web Services (AWS)** console.
2. Launch an **Ubuntu** instance (22.04 recommended).
3. Set Instance type to **t2.micro** (eligible for free tier).
4. Configure Security group to allow:
   - **Port 22** → SSH
   - **Port 8080** → Jenkins UI
5. Connect to your EC2 instance via SSH:
   ```bash
   ssh -i your-key.pem ubuntu@your-ec2-public-ip
   ```

## 🛠 Step 2 — Update System

Always update your system packages before installing new software:
```bash
sudo apt update
sudo apt upgrade -y
```

## ☕ Step 3 — Install Java (Required for Jenkins)

Jenkins requires Java to run. Install OpenJDK 17:
```bash
sudo apt install openjdk-17-jdk -y
```

Check the Java version to verify installation:
```bash
java -version
```

## 📦 Step 4 — Install Jenkins

Add the Jenkins repository key:
```bash
curl -fsSL https://pkg.jenkins.io/debian/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null
```

Add the Jenkins apt repository:
```bash
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
```

Update package lists again:
```bash
sudo apt update
```

Install Jenkins:
```bash
sudo apt install jenkins -y
```

## ▶️ Step 5 — Start Jenkins

Start and enable the Jenkins service to run on boot:
```bash
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

Check the status to ensure it's running:
```bash
sudo systemctl status jenkins
```

## 🌐 Step 6 — Access Jenkins UI

Open your web browser and navigate to:
```text
http://your-ec2-public-ip:8080
```

Jenkins will prompt you for an initial administrative password. Retrieve it by running:
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
Copy the output and paste it into the browser setup screen.

## 🔌 Step 7 — Install Plugins

1. In the browser setup, choose **Install Suggested Plugins**.
2. Wait for the installation to finish.
3. Create your first admin user with a username and password.

## 🧪 Step 8 — Create Sample Jenkins Job

1. On the Jenkins dashboard, click **New Item**.
2. Select **Freestyle Project** and name it `sample-job`.
3. Scroll down to the **Build** section and select **Execute shell** from the Add build step dropdown.
4. Add the following script:
   ```bash
   echo "Hello Ravi ❤️"
   echo "Welcome to Jenkins CI/CD"
   date
   ```
5. Click **Save**.

## ▶️ Step 9 — Run Job

1. On the job page, click **Build Now**.
2. Wait for the build to complete, then click on the build number under Build History.
3. Open **Console Output**.
4. You should see output similar to:
   ```text
   Hello Ravi ❤️
   Welcome to Jenkins CI/CD
   Mon Mar 16 ...
   ```

🎉 **Congratulations — your Jenkins installation and first pipeline are working successfully!**