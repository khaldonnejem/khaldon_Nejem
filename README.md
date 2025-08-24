# Real Estate Application - Final Project

**Student Name:** Khaldon Rafat Nejem (خلدون رأفت نجم)  
**Student Number:** 1949011059  
**Course:** Mobile Applications Development (تطوير تطبيقات الهواتف الذكية)  
**Video Link:** https://drive.google.com/file/d/1m64uKO4LIKy7Q42f1SXfOxRUw2daImK6/view?usp=drive_link
**Submitted to:** Dr. Amal Al-Jarousha

---

## Project Overview

This Android application is a final project designed to provide a modern and intuitive platform for browsing real estate listings. The app demonstrates core Android development concepts, focusing on a dynamic user interface, efficient data handling, and a clean, user-friendly design.

## Key Features

- **Dynamic Property Listings:** The main list of properties is fetched in real-time from **Firebase Realtime Database**, ensuring the content is always up-to-date without needing an app update.
- **Interactive Category Filtering:** Users can filter the property list by type (e.g., House, Apartment, Villa) using interactive buttons, which instantly updates the displayed results.
- **Detailed Property View:** Tapping on any property takes the user to a dedicated details screen with more comprehensive information.
- **Functional Bottom Navigation:** The app includes a fully functional bottom navigation bar for easy access to different sections of the application (Home, Cart, Saved, Settings, Profile).

## Technical Specifications & Requirements Met

This project was built using modern Android development practices to fulfill the course requirements.

- **Development Environment:** Android Studio
- **Language:** Java
- **UI Design:** XML with ConstraintLayout
- **View Component:** The project utilizes a **RecyclerView** to efficiently display a scrollable list of items. This is the modern and recommended successor to ListView/GridView.
- **Custom Adapter:** A custom adapter (`ListItemsAdapter`) was implemented to bind the property data to the RecyclerView, fulfilling the project requirement for a custom adapter implementation.
- **Cloud-Based Database:** **Firebase Realtime Database** is used as the backend to store and retrieve all property listings, demonstrating competency in integrating cloud services.
- **View Binding:** The project uses View Binding to interact with UI components, resulting in safer and more efficient code.
