
---

# ⭐ **Intelligent Procurement Companion Platform**

### *A MERN-based Procurement System Inspired by SAP Workflows with Analytics, Vendor Scoring & Fraud Detection*

---

## 📌 **Overview**

The **Intelligent Procurement Companion Platform** is a full-stack **MERN** application designed as a modern, intelligent extension of traditional SAP-based procurement workflows.

Instead of replicating SAP, this project focuses on **simplifying employee workflows** and adding **intelligent capabilities** that are typically missing in SAP Logon GUI, such as:

* Vendor performance scoring
* Fraud & anomaly detection
* Monthly spend analytics
* Clean, modern PR/PO management UI

This project is built using real practical insights gained from hands-on experience in the **PPC (Production Planning & Control)** department using **SAP Logon**.

---

## 🚀 **Features**

### ✔ **1. Procurement Portal (PR → Approval → PO)**

* Create Purchase Requests (PRs)
* Approve / Reject PRs
* Convert Approved PRs into Purchase Orders (POs)
* Track all PR/PO workflows in an intuitive React interface

---

### ✔ **2. Vendor Performance Scoring**

Each vendor gets a dynamic score based on:

* On-time delivery
* Quality score
* Pricing score

Scores help identify:

* Best vendors
* High-risk / inconsistent vendors
* Default vendor recommendations

---

### ✔ **3. Analytics Dashboard**

Visual analytics using **Recharts**:

* Monthly spend trend
* Total PRs/POs
* Open PO status
* PR → PO cycle metrics

This provides insights that SAP GUI does not display in one place.

---

### ✔ **4. Fraud & Anomaly Detection**

Rule-based fraud engine that triggers alerts when:

* PO amount is unusually high
* Delivery date makes no sense
* Sudden price spikes
* Repeated orders to same vendor in a short time

Alerts stored as records and shown in a dedicated dashboard.

---

## 🧱 **Tech Stack**

### **Frontend**

* React.js
* React Router
* Axios
* Recharts

### **Backend**

* Node.js
* Express.js
* Mongoose
* MongoDB
* dotenv, cors

### **Architecture**

* REST API
* MVC structured backend
* Modular routing & schema separation

---

## 📂 **Project Structure**

```
intelligent-procurement-platform/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── .env.example
│   ├── config/
│   │   └── db.js
│   ├── models/
│   │   ├── PurchaseRequest.js
│   │   ├── PurchaseOrder.js
│   │   ├── Vendor.js
│   │   └── FraudAlert.js
│   ├── routes/
│   │   ├── prRoutes.js
│   │   ├── poRoutes.js
│   │   ├── vendorRoutes.js
│   │   ├── analyticsRoutes.js
│   │   └── fraudRoutes.js
│   └── utils/ (optional)
│
├── frontend/
│   ├── src/
│   │   ├── App.js
│   │   ├── index.js
│   │   ├── api.js
│   │   ├── components/
│   │   │   └── Navbar.jsx
│   │   └── pages/
│   │       ├── DashboardPage.jsx
│   │       ├── PRListPage.jsx
│   │       ├── CreatePRPage.jsx
│   │       ├── CreatePOPage.jsx
│   │       ├── POListPage.jsx
│   │       ├── VendorsPage.jsx
│   │       ├── FraudAlertsPage.jsx
│   │       └── AnalyticsPage.jsx
│   ├── package.json
│
└── README.md
```

---

## ⚙️ **Setup & Installation**

### **1️⃣ Backend Setup**

```bash
cd backend
npm install
```

Copy `.env.example` → `.env`:

```
MONGO_URI=your_mongo_connection_string
PORT=5000
```

Run backend:

```bash
npm run dev
```

Backend runs on:
👉 `http://localhost:5000`

---

### **2️⃣ Frontend Setup**

```bash
cd frontend
npm install
npm start
```

Frontend runs on:
👉 `http://localhost:3000`

---

## 🧪 **How to Use the System**

1. Open the frontend: `http://localhost:3000`
2. Add vendors (Vendor Page)
3. Create a PR (Create PR Page)
4. Approve the PR (PR List Page)
5. Create a PO for an approved PR (Create PO Page)
6. View analytics, vendor scores, and fraud alerts anytime

---

## 🎯 **Real-World Value**

This project demonstrates:

* Understanding of SAP procurement workflows
* Practical PPC department experience
* Full-stack MERN development
* Enterprise data flow understanding
* Ability to build intelligent business systems
* Fraud detection logic implementation

Perfect for roles in:
✔ Full Stack Development
✔ Software Engineering
✔ ERP/Business Systems
✔ SAP/ERP Integrations
✔ IT Support/Analyst Roles

---

## 🔗 **Project Inspiration**

This system is inspired by real SAP-based operations performed during my apprenticeship in the **PPC (Production Planning & Control) Department**, where I analyzed procurement delays, material shortages, PR/PO workflows, and vendor performance.

I built this project to create a **modern, intelligent layer on top of traditional ERP workflows**.

---

## 📝 **Future Enhancements**

* Role-based authentication (Employee / Approver / Admin)
* ML-based anomaly detection (Isolation Forest / Regression Models)
* More advanced analytics (lead times, budget forecasting)
* Integration with SAP APIs (for real ERP environments)
* Docker deployment

---

## ⭐ **If You Like This Project**

Give it a ⭐ on GitHub — it helps!

---


