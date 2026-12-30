# 🌱 PreServe — AI-Assisted Food Waste Prevention

> **Predict → Prevent → Measure**

PreServe is a **Spring Boot-based food waste prevention platform** that helps retail stores identify inventory at risk of expiry and take preventive actions before food becomes waste.

## 🚀 Key Features

- 📦 **Lot-level Inventory Management** with FEFO (First Expiry, First Out)
- 🤖 **AI-assisted Waste Risk Prediction** using sales, stock, expiry and demand data
- 📈 **Demand Forecasting** and predicted leftover estimation
- 💡 **Actionable Recommendations** — discounts, bundles, visibility improvement, transfer, reorder, etc.
- 📊 **Dashboard & Analytics** for inventory, risk, demand and financial impact
- 🎯 **Action Tracking** to record and measure prevention interventions
- 🔄 **Shop-to-Shop Exchange** for transferring surplus inventory
- 🌱 **Impact Tracking** — food saved, value recovered and interventions completed
- 🔐 **Authentication** with protected user sessions
- 🌐 **English/Hindi UI** with responsive dashboard

## 🛠️ Tech Stack

**Backend:** Java 17, Spring Boot, Spring JDBC, Spring Security  
**Frontend:** HTML, CSS, JavaScript  
**Database:** MySQL / H2  
**Tools:** Maven, Docker

## ▶️ Run Locally

### H2 — No Database Setup

```bash
mvn spring-boot:run "-Dspring-boot.run.profiles=h2"
```

Open:

```text
http://localhost:8080
```

### MySQL

Configure MySQL credentials in `application.properties`, then:

```bash
mvn spring-boot:run
```

## 🧠 Core Workflow

```text
Inventory + Sales + Expiry
          ↓
   Demand Forecasting
          ↓
     Waste Risk
          ↓
 Recommendations
          ↓
 Prevention Action
          ↓
    Impact Tracking
```

## 📌 Project Goal

PreServe shifts food-waste management from **reactive reporting** to **preventive action** by helping retailers understand **what is at risk, why it is at risk, and what they can do about it.**
