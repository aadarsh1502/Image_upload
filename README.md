# Scalable Image Upload Server (No Database)

## 🚀 Overview
This project is a scalable backend system that uploads images to AWS S3, supports multiple backend instances, and uses NGINX as a load balancer. It also includes a CI pipeline using GitHub Actions.

---

## 🛠️ Tech Stack
- Node.js (Express)
- AWS S3
- NGINX (Load Balancer)
- GitHub Actions (CI)

---

## ⚙️ Features
- Upload image via API (`POST /upload`)
- Accepts JPG/PNG (Max 2MB)
- Unique file naming using UUID
- Uploads images to AWS S3
- Multiple backend instances (3001, 3002)
- NGINX load balancing (round-robin)
- CI pipeline on push & pull request

---

## 📦 Setup Instructions

### 1. Clone Repository
```bash
git clone https://github.com/aadarsh1502/Image_upload.git
cd Image_upload
