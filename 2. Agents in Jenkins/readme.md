# Setting Up Jenkins Agents (Step-by-Step Guide)

Jenkins uses a Controller-Agent architecture where the central Controller manages the environment and distributes workloads to Agents (worker nodes). This guide walks you through setting up a Jenkins agent via SSH.

## 🏗️ Step 1 — Prepare the Agent Node

1. **Launch a new Machine**: Provision a new VM, EC2 instance, or physical machine to act as your agent.
2. **Install Java**: Jenkins agents require Java to execute the Jenkins Remoting library (`agent.jar`).
   ```bash
   # On Ubuntu/Debian
   sudo apt update
   sudo apt install openjdk-17-jdk -y
   ```
3. **Verify Java Installation**:
   ```bash
   java -version
   ```

## 🔑 Step 2 — Generate SSH Key on Jenkins Controller

Before configuring the agent, you need to generate an SSH key pair on your Jenkins Controller machine. The Controller will use this key to authenticate with the Agent.

1. **SSH into your Jenkins Controller**.
2. **Switch to the `jenkins` user** (or whichever user runs Jenkins):
   ```bash
   sudo su - jenkins
   ```
3. **Generate the SSH Key Pair**:
   ```bash
   ssh-keygen -t ed25519 -C "jenkins-agent-key"
   ```
   *Press **Enter** to accept the default file location (`~/.ssh/id_ed25519`) and leave the passphrase empty.*
4. **View and copy the Public Key**:
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
   *(Save this; you need to paste it into the Agent node in the next step).*
5. **View and copy the Private Key**:
   ```bash
   cat ~/.ssh/id_ed25519
   ```
   *(Save this; you will paste this into the Jenkins Credentials in Step 4).*

## 🛡️ Step 3 — Create a Dedicated User and Setup SSH on Agent

It's a best practice to create a dedicated user for Jenkins on the agent machine.

1. **SSH into your Agent Node**.
2. **Create Jenkins User**:
   ```bash
   sudo useradd -m jenkins -s /bin/bash
   ```
3. **Switch to Jenkins User**:
   ```bash
   sudo su - jenkins
   ```
4. **Prepare the SSH Directory**:
   ```bash
   mkdir -p ~/.ssh
   chmod 700 ~/.ssh
   touch ~/.ssh/authorized_keys
   chmod 600 ~/.ssh/authorized_keys
   ```
5. **Add Controller's Public Key**: Open `~/.ssh/authorized_keys` with a text editor (like `nano`):
   ```bash
   nano ~/.ssh/authorized_keys
   ```
   Paste the **Public Key** you copied from the Jenkins Controller in Step 2. Save and exit (`CTRL+O`, `Enter`, `CTRL+X`).

## ⚙️ Step 4 — Configure Credentials in Jenkins Controller

1. Go to your Jenkins Dashboard in the web browser.
2. Navigate to **Manage Jenkins** → **Credentials**.
3. Under *Stores scoped to Jenkins*, click **(global)** domain and select **Add Credentials**.
4. **Kind**: Select `SSH Username with private key`.
5. **ID**: `agent-ssh-key` (or any unique name).
6. **Description**: `SSH Key for Jenkins Agent`.
7. **Username**: `jenkins` (or the user you created on the agent).
8. **Private Key**: Select *Enter directly* and paste the **Private Key** of the Jenkins Controller that you copied in Step 2.
9. Click **Create**.

## 🔌 Step 5 — Add the Agent to Jenkins

1. Go to **Manage Jenkins** → **Nodes** (or *Manage Nodes and Clouds*).
2. Click **New Node**.
3. **Node Name**: Enter a descriptive name (e.g., `linux-agent-1`) and check **Permanent Agent**. Click **Create**.
4. Configure the Node Details:
   - **Description**: E.g., `Ubuntu build agent`.
   - **Number of executors**: Depending on the machine's capacity (e.g., `2`).
   - **Remote root directory**: The path to the Jenkins user home directory on the agent (e.g., `/home/jenkins`).
   - **Labels**: Tags used to target this specific node in pipelines (e.g., `linux`, `ubuntu`).
   - **Usage**: Typically `Use this node as much as possible` or `Only build jobs with label expressions matching this node`.
   - **Launch method**: Select **Launch agents via SSH**.
     - **Host**: IP address of the Agent machine.
     - **Credentials**: Select the SSH credentials you created in Step 4.
     - **Host Key Verification Strategy**: Select `Non verifying Verification Strategy` (for easiest setup, though `Known hosts file` is more secure).
   - **Availability**: Keep at `Keep this agent online as much as possible`.
5. Click **Save**.

## ✅ Step 6 — Verify Agent Connection

1. Once saved, Jenkins will automatically attempt to connect to the agent.
2. Click on the node name in the **Nodes** list.
3. Click on the **Log** tab on the left menu.
4. You should see output indicating successful authentication and that the agent has connected.
   ```text
   Agent successfully connected and online.
   ```

## 🚀 Step 7 — Run a Pipeline on the Agent

To test your new agent, create a simple Declarative Pipeline that specifically targets the agent's label.

```groovy
pipeline {
    // Run this job exclusively on our new agent
    agent { 
        label 'linux' 
    }

    stages {
        stage('Test Agent') {
            steps {
                echo 'Hello from the new Jenkins Agent!'
                sh 'hostname'
                sh 'uptime'
            }
        }
    }
}
```

By following these steps, you successfully offloaded job execution from your Jenkins Controller to a connected Agent! 🎊
