<div align="center">

# 🐳 Three-Tier Docker Web Application
### Nginx · PHP-FPM · MySQL · Docker Compose · AWS EC2

*A complete signup application separated into presentation, application and database tiers.*

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## 📌 Overview

This project demonstrates a **three-tier web application** running with Docker Compose on AWS EC2.

- 🌐 **Presentation tier:** Nginx serves the HTML signup form.
- ⚙️ **Application tier:** PHP-FPM receives and processes form submissions.
- 🗄️ **Database tier:** MySQL stores submitted records in the **FCT** database.

The application uses isolated Docker networks so that Nginx cannot directly access MySQL. PHP-FPM acts as the only application bridge between the web and database tiers.

## 🏛️ Architecture

<p align="center">
  <img src="doc/pic%200.jfif" alt="Three-tier architecture" width="100%">
</p>

```mermaid
flowchart LR
    User["User / Browser"] -->|HTTP Port 80| Web["Web Tier<br/>Nginx"]
    Web -->|FastCGI Port 9000| App["Application Tier<br/>PHP-FPM"]
    App -->|MySQL Port 3306| DB[("Database Tier<br/>MySQL")]
    DB --> Volume[("Persistent Volume<br/>three-tier_myvol")]

    subgraph WebNetwork["webnet"]
        Web
        App
    end

    subgraph DBNetwork["dbnet"]
        App
        DB
    end
```

| Tier | Container | Docker Image | Network | Responsibility |
|:---:|---|---|---|---|
| 🌐 **Web** | **web** | **nginx** | **webnet** | Serves **signup.html** and forwards PHP requests to PHP-FPM |
| ⚙️ **Application** | **app** | **bitnami/php-fpm** | **webnet** and **dbnet** | Processes form submissions and communicates with MySQL |
| 🗄️ **Database** | **db** | **Custom MySQL image** | **dbnet** | Stores user records in the **FCT** database |

## ✨ Features

| | Feature | Details |
|---|---|---|
| 🌐 | **Signup form** | HTML form for name, email, website, comment and gender |
| 🐳 | **Containerised deployment** | Three containers managed by Docker Compose |
| 🔀 | **Two Docker networks** | Separates web traffic and database access |
| 💾 | **Persistent database** | The **myvol** named volume preserves MySQL data |
| 🗃️ | **Database initialisation** | **init.sql** creates the **users** table |
| ♻️ | **Backup and restore** | Uses **mysqldump** and MySQL restore commands |
| ☁️ | **AWS deployment** | Runs on an Amazon EC2 Linux instance |

## 📁 Repository Structure

```text
THREE TIER/
├── .gitignore
├── Dockerfile
├── README.md
├── default.conf
├── docker-compose.yml
├── init.sql
├── signup.html
├── submit.php
├── fct_backup.sql
└── doc/
    ├── pic 0.jfif
    ├── pic 1.jpg
    ├── pic 2.jpg
    ├── pic 3.jpg
    ├── pic 4.jpg
    ├── pic 5.jpg
    ├── pic 6.jpg
    ├── pic 7.jpg
    ├── pic 8.jpg
    ├── pic 9.jpg
    └── pic 10.jpg
```

<p align="center">
  <img src="doc/pic%201.jpg" alt="Project folder structure" width="85%">
</p>

## 🛠️ Getting Started

### Prerequisites

- AWS account and an EC2 Linux instance
- Docker
- Docker Compose
- Git
- Inbound TCP port **80** in the EC2 security group

Verify Docker:

```bash
docker --version
docker compose version
```

## 🚀 Installation and Deployment

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
cd <your-project-folder>
```

### 2. Start all containers

```bash
docker compose up -d --build
```

### 3. Verify running containers

```bash
docker compose ps
```

The project should run the **web**, **app**, and **db** containers.

<p align="center">
  <img src="doc/pic%202.jpg" alt="Docker containers running" width="85%">
</p>

### 4. Open the application

```text
http://<EC2-PUBLIC-IP>/signup.html
```

Allow inbound port **80** in the EC2 security group before opening the address.

## 🔗 Network Verification

### 5. List Docker networks

```bash
docker network ls
```

<p align="center">
  <img src="doc/pic%203.jpg" alt="Docker network list" width="85%">
</p>

### 6. Inspect the web network

```bash
docker network inspect three-tier_webnet
```

This network contains the **web** and **app** containers.

<p align="center">
  <img src="doc/pic%204.jpg" alt="Web network inspection" width="85%">
</p>

### 7. Inspect the database network

```bash
docker network inspect three-tier_dbnet
```

This network contains the **app** and **db** containers.

<p align="center">
  <img src="doc/pic%205.jpg" alt="Database network inspection" width="85%">
</p>

## 💾 Volume Verification

### 8. List Docker volumes

```bash
docker volume ls
```

The named volume **three-tier_myvol** persists MySQL data.

<p align="center">
  <img src="doc/pic%206.jpg" alt="Docker volume list" width="85%">
</p>

## 📸 Application Screenshots

### 9. Submit the signup form

Enter the name, email, website, comment and gender, then select **Submit**.

<p align="center">
  <img src="doc/pic%207.jpg" alt="Signup form" width="85%">
</p>

### 10. Confirm the successful submission

After PHP processes the form and MySQL accepts the record, the success page appears.

<p align="center">
  <img src="doc/pic%208.jpg" alt="Successful submission" width="85%">
</p>

## 🗄️ Database Verification

### 11. View the saved records

```bash
docker compose exec db mysql -uroot -proot FCT -e "SELECT * FROM users;"
```

<p align="center">
  <img src="doc/pic%209.jpg" alt="MySQL records" width="85%">
</p>

## ♻️ Backup and Restore

### 12. Create a backup

```bash
docker compose exec -T db mysqldump \
  -uroot -proot \
  --single-transaction \
  --set-gtid-purged=OFF \
  FCT > fct_backup.sql
```

Verify the backup file:

```bash
ls -lh fct_backup.sql
grep "INSERT INTO" fct_backup.sql
```

<p align="center">
  <img src="doc/pic%2010.jpg" alt="Database backup" width="85%">
</p>

### 13. Restore the backup

```bash
docker compose exec -T db mysql -uroot -proot FCT < fct_backup.sql
```

> ⚠️ The backup file may contain personal or sensitive records. It is ignored by Git using **.gitignore**.

## ⏯️ Stop and Restart

Stop containers while preserving database data:

```bash
docker compose stop
```

Start them again:

```bash
docker compose up -d
```

## 🧰 Useful Commands

| Command | Purpose |
|---|---|
| **docker compose ps** | Check service status |
| **docker compose logs -f** | Follow all container logs |
| **docker compose logs web** | View Nginx logs |
| **docker compose logs app** | View PHP-FPM logs |
| **docker compose logs db** | View MySQL logs |
| **docker compose restart web** | Restart Nginx |
| **docker compose down** | Remove containers and networks |
| **docker compose down -v** | Remove containers, networks and database volume |

> ⚠️ **docker compose down -v** permanently deletes all stored database data.

## 🔒 Security

The current setup is suitable for a Docker architecture demonstration, but it needs hardening before production use:

- Replace hard-coded database passwords with Docker secrets or environment variables.
- Use PHP prepared statements to prevent SQL injection.
- Validate every submitted field on the server.
- Enable HTTPS using a reverse proxy or TLS-enabled Nginx.
- Restrict MySQL access to the application network.
- Never commit database backups, passwords or personal form data.

## 🗺️ Roadmap

- [ ] Add PHP prepared statements
- [ ] Add environment-variable configuration
- [ ] Add container health checks
- [ ] Add HTTPS with a custom domain
- [ ] Add automated application testing
- [ ] Add CI/CD with GitHub Actions or Jenkins

## 🚀 Push to GitHub

Run these commands from the project directory:

```bash
git init
git add .
git commit -m "Add three-tier Docker signup application"
git branch -M main
git remote add origin <your-github-repository-url>
git push -u origin main
```

To update an existing GitHub repository:

```bash
git add .
git commit -m "Update project documentation"
git push origin main
```

## 👤 Author

**Shivraj Kale**

---

<div align="center">⭐ If this project helped you, consider giving it a star.</div>
