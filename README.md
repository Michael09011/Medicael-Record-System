# 🏥 Medical Record System (EMR)

A simple educational **Electronic Medical Record (EMR)** web application.

Inspired by my firsthand experience with both modern EMR systems and traditional handwritten charts while working in a hospital. While existing EMRs are powerful, many felt overly complex, so I built this clean and minimal EMR system for learning purposes.

This project provides a Node.js Express API with a static frontend and can be run locally with minimal database setup.
<p align="center">
<img width="1919" height="914" alt="스크린샷 2025-12-16 034114" src="https://github.com/user-attachments/assets/42840608-ade9-495e-b34d-27b31372b2b7" />
</p>



---

## ✨ Features

- **Express-based REST API**: Lightweight and fast backend structure.
- **Sequelize ORM**: Simplified database modeling and migrations.
- **Multi-DB Support**: MySQL for development and SQLite for testing.
- **Static Frontend**: Easy-to-manage frontend located in the `public/` directory.
- **Core EMR Models**: Includes essential models such as **Patient, Encounter, and Prescription**.

---

## 🛠 Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/node.js-339933?style=for-the-badge&logo=Node.js&logoColor=white">
  <img src="https://img.shields.io/badge/express-000000?style=for-the-badge&logo=express&logoColor=white">
  <img src="https://img.shields.io/badge/sequelize-52B0E7?style=for-the-badge&logo=Sequelize&logoColor=white">
  <img src="https://img.shields.io/badge/mysql-4479A1?style=for-the-badge&logo=MySQL&logoColor=white">
  <img src="https://img.shields.io/badge/html5-E34F26?style=for-the-badge&logo=html5&logoColor=white">
  <img src="https://img.shields.io/badge/css3-1572B6?style=for-the-badge&logo=css3&logoColor=white">
  <img src="https://img.shields.io/badge/javascript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
</p>

---

### 🚀 Quick Start

To get the system running locally:

### 1. Install Dependencies
```bash
npm install
```
### 2. Start Development Server
```
npm run dev
```
### 3. Access the Application
```
Open the following URL in your browser:

http://localhost:3000
```
## 📄 Usage

> [!NOTE]  
> This project is developed strictly for education and personal learning purposes only.  
> It should not be used in a real medical environment.


## 📬 Contact

If you have any questions, feel free to reach out:
<p align="left"> <a href="mailto:michaela00u@gmail.com"> <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail Badge" /> </a> </p>
Email: michaela00u@gmail.com

## Local development configuration

Copy `.env.example` to `.env` and set your own values. Never commit local database credentials, database dumps, or real patient data. Use synthetic demo data and a non-admin database account.
