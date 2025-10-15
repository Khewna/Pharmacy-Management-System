# 💊 MEDSPRINT – Pharmacy Management System

The **Pharmacy Management System (MEDSPRINT)** is a web-based application designed to simplify the process of buying and managing medicines and healthcare products online.  
The system provides an easy-to-use interface for customers and an efficient data management backend for pharmacies, ensuring accuracy, accessibility, and security of pharmaceutical data.

---

## 📘 Abstract

In today’s digital healthcare environment, efficient management of pharmaceutical data is vital for improving patient care, maintaining inventory, and ensuring regulatory compliance.  
This project focuses on building a simplified version of a **Pharmacy Database Management System** that allows users to search, view, and purchase medicines easily while enabling automated backend management through **MongoDB**.

The platform consists of two main components:
1. **User Interface:** Collects user details such as name and email.
2. **Medicine Interface:** Allows users to search for medicines, view dosage, strength, usage, and image, and check availability.

---

## 🧠 Introduction

With the rapid evolution of healthcare and pharmaceuticals, a digital platform is needed to bridge the gap between pharmacies and customers.  
**MEDSPRINT** aims to provide users with a seamless way to purchase medicines and learn about their properties, while ensuring secure data management and a user-friendly experience.  
The system guarantees authenticity, regulatory compliance, and customer privacy, creating a trustworthy online pharmacy platform.

---

## 🏗️ System Architecture

The project follows a **frontend–backend integrated model** where:
- **Frontend:** HTML and CSS create a responsive user interface.
- **Backend:** MongoDB handles all user and medicine data.
- **Integration:** JavaScript connects both layers to create a dynamic, data-driven web experience.

---

## 🗃️ Database Design

The system uses **MongoDB Atlas** as its database, organized into collections for users, medicines, carts, and contacts.

### 📂 Collections

#### 1. User Database
| Attribute | Type |
|------------|------|
| Id | ObjectId |
| Name | String |
| Email | String |
| Password | String |

#### 2. Medicine Database
| Attribute | Type |
|------------|------|
| Id | ObjectId |
| Name | String |
| Description | String |
| Dosage Form | String |
| Strength | String |
| Availability | String |
| Photo | String |
| MRP | String |

#### 3. Cart Database
| Attribute | Type |
|------------|------|
| Id | ObjectId |
| Name | String |
| Description | String |
| Photo | String |
| MRP | String |
| Quantity | Integer |

#### 4. Contact Database
| Attribute | Type |
|------------|------|
| Id | ObjectId |
| Name | String |
| Email | String |
| Message | String |

---

## 🧩 Methodology

1. **Database Creation:**
   - Created a MongoDB cluster named *MedicineCluster* with collections for users and medicines.
   - Added structured data entries for both, ensuring clean schema design.

2. **Frontend Development:**
   - Built responsive web pages using **HTML** and **CSS**.
   - Designed sections for *Shop*, *Login*, *Signup*, *About Us*, and *Contact Us*.

3. **Backend Integration:**
   - Connected the frontend and MongoDB database using **JavaScript**.
   - Enabled real-time data fetching and updates using MongoDB’s `connect` feature.

4. **Dynamic Data Display:**
   - On searching a medicine, the system fetches and displays:
     - Use and description of the medicine  
     - Dosage form and strength  
     - Image and availability  

5. **Auto-Update Mechanism:**
   - Any changes made in the database (e.g., new stock or updated details) are automatically reflected on the website without manual code changes.

---

## ⚙️ Tools & Technologies

- **Frontend:** HTML, CSS, JavaScript  
- **Backend:** MongoDB Atlas  
- **Database Tools:** MongoDB Compass, Atlas Cloud Interface  
- **Version Control:** Git & GitHub  

---

## 🚀 Steps to Run the Project

```bash
# Step 1: Clone the repository
git clone https://github.com/Khewna/Pharmacy-Management-System.git
cd Pharmacy-Management-System

# Step 2: Set up MongoDB connection
# Create a cluster in MongoDB Atlas and connect it using your connection string

# Step 3: Open index.html in your browser
# Make sure your backend is connected using JavaScript and MongoDB URI
