# Jenkins on an AWS EC2 Instance

## What is Jenkins?

Jenkins is an open-source automation server used to build, test, and deploy software. It can run jobs manually or automatically when changes are pushed to a source-code repository. Jenkins pipelines describe these workflows as code, helping teams deliver changes consistently.

## EC2 instance shown in the screenshots

The screenshots show an Ubuntu EC2 instance in `us-east-1` with instance type `t3.micro`. The machine was named `jenkins-server`; its public IP and DNS are assigned by AWS and can change, so use the current values shown in your EC2 console rather than copying them from a screenshot.

## 1. Configure the EC2 instance

1. In the AWS console, launch an Ubuntu Server EC2 instance and select a key pair you can access.
2. In the instance's security group, add inbound rules:
   - **SSH**, TCP port `22`, source **My IP**.
   - **Custom TCP**, port `8080`, source **My IP**. Jenkins uses port 8080 by default. Avoid allowing access from `0.0.0.0/0` except temporarily for a controlled test.
3. Wait until the instance is running, then copy its current public IPv4 address.
4. Connect from a terminal, replacing the placeholders with your key file and instance address:

   ```bash
   ssh -i /path/to/key.pem ubuntu@<EC2-PUBLIC-IP>
   ```

5. Optionally set the server hostname as in the screenshot:

   ```bash
   sudo hostnamectl set-hostname jenkins-server
   ```

## 2. Install Jenkins

Run these commands on the Ubuntu instance. Jenkins requires a supported Java runtime; this installs Java 21 and the Jenkins LTS Debian package.

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre
java -version

sudo install -d -m 0755 /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" \
  | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins --no-pager
```

The service status should show `active (running)`, as in the screenshot.

## 3. Finish the initial setup

1. In a browser, open `http://<EC2-PUBLIC-IP>:8080`, using the instance's current public IP.
2. Retrieve the one-time administrator password on the instance:

   ```bash
   sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   ```

3. Enter the password in the setup page and choose **Install suggested plugins**.
4. When prompted, sign up by creating the first Jenkins administrator account. Enter a username, password, full name, and email address, then save the account. This creates an account on your Jenkins server; Jenkins does not provide an open public sign-up page by default.
5. Complete the instance configuration and start using Jenkins with the new account.

## Useful service commands

```bash
sudo systemctl status jenkins
sudo systemctl restart jenkins
sudo journalctl -u jenkins -f
```

## Security notes

- Keep SSH and Jenkins access limited to trusted IP addresses in the EC2 security group.
- Port 8080 uses HTTP by default. For a long-running or public installation, configure HTTPS with a domain and reverse proxy, and avoid exposing Jenkins directly to the internet.
- Do not commit SSH private keys, the initial administrator password, or Jenkins credentials to this repository.
- A `t3.micro` instance has limited resources; larger workloads or additional plugins may need a larger instance.

## Screenshots

- [EC2 instance details](./Screenshot%202026-12-22%20130918.png)
- [SSH connection and Ubuntu host](./Screenshot%202026-12-22%20131408.png)
- [Jenkins service running](./Screenshot%202026-12-22%20141946.png)
