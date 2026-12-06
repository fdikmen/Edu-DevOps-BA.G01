# Jenkins Installation and Initial Setup Guide (Without Docker)

This guide covers installing Jenkins directly on a Debian/Ubuntu server using the official package repository.

## 1. Prerequisites: Installing Java 21, Git, and Go

Since the official Jenkins documentation requires Java 21 or newer for current releases, start by installing Java 21 along with Git and Go, which will be used later in the pipeline:

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre git golang-go
java -version
git --version
go version
```

> **Technical Note:** Because Jenkins is installed directly on this server, it will be able to use the installed Go and Git tools natively from its own environment.

---

## 2. Adding the Jenkins Repository and Starting the Service

After completing the prerequisites, add the official Jenkins package repository and GPG key, then install and start the Jenkins service:

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt-get update
sudo apt-get install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins --no-pager
```


---

## 3. Initial Login, Plugins, and Admin Account

Once the installation is complete, open your web browser and navigate to:

```text
http://<SERVER_PUBLIC_IP>:8080
```

*(Make sure port `8080` is open in your AWS Security Group inbound rules.)*

Retrieve the initial administrator password from the server using the following command and paste it into the setup screen:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Next, select **Install suggested plugins** to install the core plugins, and create your administrator (`admin`) account.

---

## 4. Production Environment Note

In a real production environment, ensure that dedicated security, authorization, backup, and update policies are properly designed and implemented.
