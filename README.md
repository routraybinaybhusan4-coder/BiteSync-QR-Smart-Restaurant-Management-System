# 🍽️ BiteSync QR – Smart Restaurant Management System

A real-time, QR-based restaurant ordering and operations web application featuring four synchronized interfaces: **Customer QR Menu**, **Kitchen Display System (KDS)**, **Staff & Floor Dashboard**, and **Admin Panel**.

🔗 **Live Demo:** [View Deployed App](https://bitesync-qr.vercel.app)

---

## 📸 Screenshots

### Customer QR Menu

![Customer QR Menu](Screenshot%202026-12-21%20212221.png)


### Kitchen Display System (KDS)

![Kitchen Display System](Screenshot%202026-12-21%20212239.png)


### Staff Floor

![Staff](Screenshot%202026-12-21%20212312.png)


### Admin Dashboards

![Admin Dashboard](Screenshot%202026-12-21%20212341.png)

![Admin Dashboard](Screenshot%202026-12-21%20212423.png)

---

## ✨ Key Features

* **Customer QR Menu:** Table-specific menu browsing, item customization (spice level, notes), live cart, waiter call button, real-time order status tracker, and digital billing.
* **Kitchen Display System (KDS):** Dark-mode live order queue showing table numbers, order timers, and one-click status updates (`Pending` → `Preparing` → `Ready`).
* **Staff & Floor Dashboard:** Real-time table occupancy monitoring, instant waiter-call alerts, and billing management.
* **Admin Panel:** Menu item management, table configuration, QR code generation, and sales overview.
* **Real-Time Multi-Tab Sync:** Instant updates across open browser tabs without page reloads using the `BroadcastChannel` API and `localStorage`.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3, Vanilla JavaScript (Modular Architecture)
* **Real-Time Sync:** Browser `BroadcastChannel` API & `localStorage`
* **QR Generation:** Client-side QR encoding

---

## 🚀 How to Run & Test Locally

1. Clone or download the repository:
   ```bash
   git clone [https://github.com/your-username/bitesync-qr-restaurant.git](https://github.com/your-username/bitesync-qr-restaurant.git)
   ```
2. Open `index.html` using **VS Code Live Server** (or directly in your browser).
3. **Test Real-Time Sync:** Open the app in **two separate browser tabs** side by side—keep one on the **Customer Menu** and the other on the **Kitchen Display**. Place an order in Tab 1 and watch it appear instantly in Tab 2.

---

## 🗺️ Future Enhancements

* Backend integration with **Node.js, Express, MongoDB, and Socket.IO** for cross-device real-time syncing.
* Role-based authentication (JWT) for Admin, Staff, and Kitchen logins.
* Online payment gateway integration (Razorpay / Stripe).
