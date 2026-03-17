# 🍽️ Golden Spoon Restaurant Website

A modern, fully responsive restaurant landing page built using **HTML, CSS, and JavaScript**. This project focuses on delivering a clean UI, smooth UX, and real-world business features like table reservation, menu filtering, and WhatsApp integration.

---

## 🚀 Project Overview

Golden Spoon is a **front-end restaurant website** designed to simulate a real-world business scenario. It combines aesthetic design with functional features such as:

* Interactive menu filtering
* Reservation system (WhatsApp + Email + Google Sheets)
* Image gallery with lightbox
* Testimonials section
* Scroll progress indicator
* Fully responsive layout

This project is ideal for:

* Frontend developers building portfolio projects
* Freelancers targeting restaurant clients
* Learning real-world UI/UX implementation

---

## 🎯 Key Features

### 🧭 Navigation & UX

* Sticky navigation bar
* Smooth section-based layout
* Scroll progress bar for better UX feedback

### 🏠 Hero Section

* Full-screen hero banner with overlay
* Strong CTA: **Book Table**
* Promotional messaging (e.g., 50% discount)

### 📖 About Section

* Business story and positioning
* Two-column responsive layout
* CTA for visiting/contact

### 🍔 Menu Section

* Category-based filtering:

  * Burger
  * Steak
  * Salad
  * Dessert
* Dynamic UI using JavaScript
* Card-based modern layout

### 💬 Testimonials

* Social proof section
* Customer reviews with profile images
* Builds trust and credibility

### 🖼️ Gallery + Lightbox

* Image grid layout
* Click-to-expand lightbox functionality
* Enhances visual engagement

### 📍 Contact Section

* Business information (address, phone, email)
* Map placeholder (can be replaced with Google Maps embed)
* CTA for reservation

### 📅 Reservation System (Core Feature)

Multi-channel reservation system:

1. **WhatsApp Integration**
2. **EmailJS (email notification)**
3. **Google Sheets (data storage)**

Flow:

* User fills form →
* Data sent to:

  * WhatsApp (instant message)
  * Email (via EmailJS)
  * Google Sheets (via Apps Script)

### 🧾 Footer

* Navigation links
* Branding
* Clean minimal design

---

## 🛠️ Tech Stack

| Technology           | Purpose                       |
| -------------------- | ----------------------------- |
| HTML5                | Structure                     |
| CSS3                 | Styling & responsiveness      |
| JavaScript (Vanilla) | Interactivity                 |
| EmailJS              | Sending emails                |
| Google Apps Script   | Storing data in Sheets        |
| WhatsApp API         | Direct customer communication |
| Google Fonts         | Typography                    |

---

## ⚙️ Configuration Setup

Before using the project, update the following variables in the script:

```js
const phone = "8801234567890"; 
const googleScriptURL = "YOUR_GOOGLE_SCRIPT_URL";
emailjs.init("YOUR_PUBLIC_KEY");
```

### 🔑 EmailJS Setup

1. Create account on EmailJS
2. Create:

   * Service ID
   * Template ID
3. Replace:

```js
emailjs.send("service_id", "template_id", {...})
```

---

### 📊 Google Sheets Integration

1. Create a Google Sheet
2. Use Apps Script to create a POST endpoint
3. Deploy as Web App
4. Paste URL in:

```js
const googleScriptURL = "YOUR_GOOGLE_SCRIPT_URL";
```

---

## 📱 Responsive Design

* Mobile-friendly layout
* Flexbox & Grid used
* Breakpoints optimized for:

  * Mobile
  * Tablet
  * Desktop

---

## 🧠 Architecture Breakdown

### UI Layer

* Sections split logically:

  * Hero
  * About
  * Menu
  * Testimonials
  * Gallery
  * Contact

### Logic Layer

* Menu filtering function
* Lightbox event handling
* Modal open/close logic
* Form validation + submission

### Integration Layer

* WhatsApp API
* EmailJS API
* Google Apps Script API

---

## 📈 Strategic Value (Why This Project Matters)

This is not just a UI project — it's a **business-ready landing page**.

### Real-world use cases:

* Restaurant booking system
* Lead generation page
* Freelance client delivery

### Freelancing angle:

You can easily sell this as:

* “Restaurant Website Package”
* Add-ons:

  * Custom domain
  * Hosting
  * SEO optimization

---

## ⚠️ Limitations

* No backend (pure frontend project)
* Google Sheets integration requires manual setup
* No payment gateway integration

---

## 🔥 Future Improvements

If you want to level this up:

### High-impact upgrades:

1. Add **online payment system**
2. Replace map placeholder with real Google Maps embed
3. Add **admin dashboard (Firebase / Supabase)**
4. Convert into **React / Next.js app**
5. Add **CMS (for menu management)**

---

## 🧩 Learning Outcomes

From this project, you learn:

* Real-world UI structuring
* DOM manipulation
* API integration (EmailJS, WhatsApp)
* UX thinking for business websites
* How to convert a static site into a lead machine

---

## 📌 Conclusion

Golden Spoon is a **portfolio-grade project** that demonstrates both design and practical business functionality. It’s a strong foundation if your goal is:

* Freelancing
* Building SaaS products
* Creating niche-based websites

---

## 📎 License

This project is free to use for personal and commercial purposes.

---

## 👨‍💻 Author

- Naimul Islam Mehedi 
- Email: mehedi.interface@gmail.com 
