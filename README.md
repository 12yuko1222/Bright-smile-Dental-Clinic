# 🦷 Bright Smile Dental Clinic Website

A clean, multi-page static website designed for **Bright Smile Dental Clinic** (located in Basra, Iraq). The project allows patients to explore dental services, view discounted pricing, learn about the medical team, and book appointments online[cite: 5, 7].

---

## ✨ Features

* **Home Page (`home.html`):** 
  * Clinic overview and key highlights (*Why choose us*).
  * Step-by-step booking guide[cite: 7].
  * Dental terminology glossary (`<dl>`) for patient awareness[cite: 7].
  * Structured table displaying the medical team and their specialties[cite: 7].
* **Services & Pricing (`content.html`):** 
  * Detailed showcase of treatments (Teeth Cleaning, Fillings, Braces) with visual previews[cite: 2, 3, 5, 6].
  * Transparent pricing in Iraqi Dinar (IQD) highlighting limited-time discounts using `<del>` and `<ins>` tags[cite: 5].
* **Appointment Booking (`booking.html`):** 
  * Interactive booking form organized with `<fieldset>` sections for personal details and appointment preferences[cite: 1].
  * Options to select specific services, preferred doctors, dates, times, and additional medical notes[cite: 1].
* **Patient Portal (`login.html`):** 
  * Dedicated forms for existing patients to log in and new patients to register an account[cite: 8].
* **Consistent UI Styling (`style.css`):** 
  * Cohesive medical color palette (Teal `#0b7285`, Dark Teal `#095c6b`, Soft Aqua `#e6f4f6`, and Gold accents `#e8a900`) paired with a custom SVG clinic logo[cite: 9, 10].

---

## 📁 Project Structure

```text
bright-smile-clinic/
├── home.html         # Main landing page
├── content.html      # Services and pricing page
├── booking.html      # Appointment reservation form
├── login.html        # Patient login & registration page
├── style.css         # Global stylesheet
├── logo.svg          # Custom vector clinic logo
├── clinic.jpg        # Clinic banner image
├── cleaning.jpg      # Teeth cleaning service image
├── filling.jpg       # Dental filling service image
└── braces.jpg        # Orthodontic braces service image
