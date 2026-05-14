# Digital-notice-board
Cloud Integrated Digital Notice Board using ESP32 with hybrid cloud (Google Drive) and USB-based offline display system for real-time institutional communication.
# 📢 Cloud Integrated Digital Notice Board

## 📌 Project Overview

The **Cloud Integrated Digital Notice Board** is an IoT-based system designed to replace traditional paper notice boards with a smart, digital solution. It uses an ESP32 microcontroller to display notices on an LCD screen from both **cloud storage (Google Drive)** and **offline USB storage**.

This hybrid approach ensures **continuous operation even without internet connectivity**, making it reliable and efficient for institutions.

---

## 🎯 Objectives

* Eliminate paper-based notices
* Enable real-time remote updates
* Provide offline functionality using USB
* Ensure uninterrupted communication

---

## ⚙️ Features

* 🌐 Cloud-based notice update (Google Drive)
* 🔌 Offline mode using USB pen drive
* 🔄 Automatic switching between Cloud and USB
* 🖼️ Image slideshow display on LCD
* 📶 Wi-Fi enabled using ESP32
* 💡 Cost-effective and eco-friendly system

---

## 🛠️ Technologies Used

* **ESP32 Microcontroller**
* **IoT (Internet of Things)**
* **Google Drive API**
* **Arduino IDE (Embedded C/C++)**
* **TFT LCD Display (SPI Interface)**
* **USB OTG Interface**

---

## 🧩 Hardware Components

* ESP32 Development Board
* TFT LCD Display (320x240)
* USB Host Module (OTG)
* USB Pen Drive (FAT32)
* 5V Power Supply

---

## 🏗️ System Architecture

The system works in two modes:

### ☁️ Cloud Mode

* Images uploaded to Google Drive
* ESP32 fetches data via Wi-Fi
* Displays notices in real-time

### 💾 USB Mode

* Reads images from USB pen drive
* Displays without internet
* Ensures uninterrupted operation

---

## 🔄 Working Principle

1. System powers ON
2. ESP32 checks Wi-Fi connection
3. If connected → Fetch from cloud
4. If not → Switch to USB mode
5. Display images in slideshow

---

## 📊 Results

* Real-time update delay: **3–5 seconds**
* Smooth slideshow transitions
* Reliable performance in both modes

---

## 🚀 Future Enhancements

* Text-based notice display
* Mobile/Web admin panel
* Multi-display synchronization
* Scheduled notice system
* E-paper display integration

---

## 🌱 Impact

* Reduces paper usage 📉
* Saves cost 💰
* Improves communication efficiency ⚡
* Supports smart campus initiatives 🎓

---

## 👨‍💻 Team Members

* Kabil B
* Kanishkumar J
* Karmugilan R
* Kaushik Kumar V
* Kavin R
* Kumaravel S
* Logith Kishore G
* **Sarathi M**

---

## 📄 Project Report

📁 Available in the `/report` folder

---

## ⭐ Conclusion

This project provides a **low-cost, scalable, and reliable digital notice system** using IoT and hybrid technology, suitable for colleges, offices, and public environments.

---
