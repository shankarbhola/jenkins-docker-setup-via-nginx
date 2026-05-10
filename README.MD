## Step 1: Remove old Jenkins (cleanup)

```bash
sudo systemctl stop jenkins 2>/dev/null
sudo apt remove --purge -y jenkins 2>/dev/null
sudo rm -rf /var/lib/jenkins /etc/jenkins /var/log/jenkins
sudo rm -f /etc/apt/sources.list.d/jenkins.list
sudo rm -f /usr/share/keyrings/jenkins-keyring.asc
sudo apt autoremove -y && sudo apt update
```

---

## Step 2: Install Docker

```bash
curl -fsSL https://get.docker.com | sudo sh
```

```bash
sudo usermod -aG docker $USER
```

```bash
sudo systemctl start docker && sudo systemctl enable docker
```

```bash
docker --version
```

---

## Step 3: Create Jenkins volume

```bash
docker volume create jenkins_data
```

---

## Step 4: Run Jenkins container

```bash
docker run -d \
  --name jenkins \
  --restart=unless-stopped \
  -p 9090:8080 \
  -p 50000:50000 \
  -v jenkins_data:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts
```

---

## Step 5: Check container is running

```bash
docker ps
```

You should see `jenkins` in the list with port `0.0.0.0:9090->8080`.

---

## Step 6: Get admin password

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Copy that password.

---

## Step 7: Open Jenkins in browser

```
http://<your-ec2-ip>:9090
```

Paste the password from Step 6 → click **Install suggested plugins** → create your admin user.

---

## Step 8: Install Node.js inside Jenkins

```bash
docker exec -u root jenkins bash -c "
  curl -fsSL https://deb.nodesource.com/setup_20.x | bash - &&
  apt install -y nodejs
"
```

```bash
docker exec jenkins node -v
docker exec jenkins npm -v
```

---

## Step 9: Open port 9090 on EC2

Go to your EC2 console → **Security Groups** → **Inbound Rules** → Add rule:

| Type | Port | Source |
|------|------|--------|
| Custom TCP | 9090 | 0.0.0.0/0 |
| Custom TCP | 50000 | 0.0.0.0/0 |

---

Once you see the Jenkins dashboard, let me know and we'll set up the pipeline job for your `production` branch!


The 403 + redirect issue is because Jenkins doesn't know it's running behind a reverse proxy at `/jenkins/`. You need to tell Jenkins its prefix.

## Fix: Set Jenkins prefix flag

```bash
# Stop and remove current container
docker stop jenkins
docker rm jenkins

# Run again with --prefix flag
docker run -d \
  --name jenkins \
  --restart=unless-stopped \
  -p 9090:8080 \
  -p 50000:50000 \
  -v jenkins_data:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -e JENKINS_OPTS="--prefix=/jenkins" \
  jenkins/jenkins:lts
```

---

## Fix Nginx config too

Your current config is missing a trailing slash fix and the prefix header. Update it to:

```nginx
location /jenkins/ {
    proxy_pass         http://localhost:9090/jenkins/;
    proxy_set_header   Host $host;
    proxy_set_header   X-Real-IP $remote_addr;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Proto $scheme;
    proxy_set_header   X-Forwarded-Host $host;
    proxy_set_header   X-Forwarded-Port $server_port;
    proxy_redirect     http://localhost:9090/jenkins/ /jenkins/;
}
```

---

## Reload Nginx

```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

## Then access Jenkins at

```
https://yourdomain.duckdns.org/jenkins/
```

The login page will now correctly be at `/jenkins/login` instead of redirecting to `/login`.
