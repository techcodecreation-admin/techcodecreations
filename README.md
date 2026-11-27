# Tech Code Creations

> **"Your Vision | Our Code | Your Website"**  
> Professional Website Development & Digital Solutions  
> **Founder & Lead Developer:** KUBERAMOORTHY S  
> **Contact Phone / WhatsApp:** [+91 8248688471](tel:8248688471)  
> **Address:** 85/A Seenivasa nagar, Sakkottai Post, Kumbakonam, Tamil Nadu  

---

## 🌟 Key Features & Sections

1. **Brand Identity & High-Tech Styling**:
   - Official 3D Glossy TC Logo integrated (`logo.png`).
   - Deep Cyber-Tech Dark Theme by default + instant Light Mode toggle.
   - Smooth glassmorphism, responsive animated device mockups, and glowing accents.

2. **Sections Included**:
   - **HOME**: Compelling agency hero with interactive MacBook/iPhone preview, statistics, and quick CTA buttons.
   - **SERVICES**: 8 core web solutions with interactive feature checklists and 1-click service booking triggers:
     - Custom Website Design
     - E-Commerce Websites
     - Mobile Responsive Design
     - Business & Corporate Websites
     - Web Applications & Dashboards
     - SEO Friendly Architecture
     - Fast & Secure Infrastructure
     - 24/7 Dedicated Support
   - **COMPLETED WEBSITES (PORTFOLIO)**:
     - **Andavar Travels** ([www.andavartravels.in](https://www.andavartravels.in)) – Travel, Tour & Cab Booking Platform.
     - **Sri Saravana Covering** ([sri-saravana-covering.vercel.app](https://sri-saravana-covering.vercel.app)) – Modern Jewelry & E-Commerce Store.
     - **Sri Moorthy Transport** ([www.srimoorthytransport.in](https://www.srimoorthytransport.in)) – Packers & Movers / Transport & Logistics Platform.
   - **ABOUT US**:
     - Founder spotlight card for **KUBERAMOORTHY S**.
     - Studio address in Kumbakonam, 4-step development process, and direct contact buttons.
   - **BOOKING NOW**:
     - Interactive website booking form with dynamic live price estimation.
     - Automatic Order ID generation (e.g., `TCC-2026-XXXX`).
     - Persistent storage in `localStorage`.
     - Order Confirmation modal with 1-click **Send Order via WhatsApp to 8248688471**.
   - **ADMIN PAGE & CONTROL PORTAL**:
     - **Security**: Master Security Key verification protected by SHA-256 cryptographic safety hashing (passwords are never stored in database or plain text).
     - Accessible via navigation link, `#admin` on main page, or standalone `admin.html`.
     - Real-time orders table displaying new bookings dynamically.
     - Editable order status dropdown (Pending, In Review, In Progress, Completed, Cancelled).
     - Full order details inspection modal.
     - 1-click WhatsApp customer chat & Phone call buttons.
     - Offline / Phone booking recording modal.
     - Export all orders to CSV / Excel.
   - **CONTACT & EMBEDDED MAP**:
     - Direct call, WhatsApp button, quick inquiry form, and interactive Google Maps iframe centered on Sakkottai, Kumbakonam.

---

## 🚀 How to Run Locally

You can run the website in any modern web browser:

### Option 1: Double-Click
Simply double-click `run_website.bat` in this folder. It will start the server and open the website in your default browser.

### Option 2: Python Command
Open PowerShell or Command Prompt in this folder and run:
```bash
python -m http.server 8080
```
Then visit:
- **Main Website:** [http://localhost:8080/index.html](http://localhost:8080/index.html)
- **Dedicated Admin Portal:** [http://localhost:8080/admin.html](http://localhost:8080/admin.html)

---

## 🔐 Admin Portal Security

| Feature | Protection |
|---|---|
| **Portal URL** | [http://localhost:8080/admin.html](http://localhost:8080/admin.html) or `index.html#admin` |
| **Authentication** | SHA-256 Cryptographic Hash Safety |
| **Database Storage** | Passwords are NEVER stored in the database or plain text |
| **Session Control** | Isolated in-memory browser session |
