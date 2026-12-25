
<div align="center">

---

## 📌 About

- A Node.js and Express API, packaged with Docker
- Image stored in Amazon ECR, run on Amazon ECS (Fargate)
- Public access through an Application Load Balancer, data in MongoDB Atlas

---

## 🗂️ Architecture

```
Browser
└── Load balancer (HTTP 80)
    └── Target group (HTTP 5000)
        └── ECS Fargate task (container: Main)
            └── MongoDB Atlas
```

| Item           | Name                           |
| -------------- | ------------------------------ |
| ECR repository | `cohort-notes-api`           |
| Cluster        | `cohort-3`                   |
| Service        | `cohort-3-notes-api-service` |
| Load balancer  | `cohort-3-notes-api-ALB`     |
| Target group   | `cohort-3-notes-api-TG`      |

---

## 🐞 Main problem

- The task was running, but the target was unhealthy: **Request timed out**
- ECS kept replacing tasks and the deployment showed **Rollback failed**
- **Cause:** the load balancer and the task shared one security group, which only allowed port 5000 from the `default` group

**Fix:** add these inbound rules to that group.

| Type       | Port | Source                  |
| ---------- | ---- | ----------------------- |
| HTTP       | 80   | `0.0.0.0/0`           |
| Custom TCP | 5000 | The same security group |

**Result:** target healthy, and `/api/health` returned `200 OK`.

---

## 📚 Other problems

| # | Problem                               | Cause                           | Fix                                                        |
| - | ------------------------------------- | ------------------------------- | ---------------------------------------------------------- |
| 1 | `SyntaxError: Unexpected token ':'` | `-p` written after image name | `docker run -p 5000:5000 cohort-notes-api`               |
| 2 | `MONGO_URI is not defined`          | No environment variable         | Use `-e` or `--env-file .env`                          |
| 3 | New `latest` image not running      | Deployment keeps the old digest | **Update service** → **Force new deployment** |

> The `localhost` text in the log was **not** the cause. `app.listen(PORT)` already accepts outside connections.

---

## ➕ Deploy next time

```powershell
# STEP 1: Log in to ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 059678287076.dkr.ecr.us-east-1.amazonaws.com

# STEP 2: Build and tag
docker build -t cohort-notes-api .
docker tag cohort-notes-api:latest 059678287076.dkr.ecr.us-east-1.amazonaws.com/cohort-notes-api:latest

# STEP 3: Push
docker push 059678287076.dkr.ecr.us-east-1.amazonaws.com/cohort-notes-api:latest
```

Then in AWS:

- Create `alb-sg` (port 80 from anywhere) and `ecs-sg` (port 5000 from `alb-sg`)
- Create the target group (type IP, port 5000, path `/api/health`)
- Create the load balancer, task definition and service
- Check that the target is **Healthy**, then open the URL

---

## 🧹 Cleanup to save credits

- Delete the ECS service, load balancer and target group
- Delete the ECR repository, log groups and cluster
- Check the **Billing** page over the next few days

---

## 🔒 Security

- Never share passwords or connection strings
- Keep `.env` in `.gitignore` and `.dockerignore`
- **To do:** change the MongoDB password that was shared

---

<div align="center">
