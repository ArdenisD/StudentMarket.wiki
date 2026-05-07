# Purpose

This document outlines the frontend and backend architecture of the StudentMarket, covering its major components, libraries, and tools, as well as how they interact.

# Architecture Diagram
<img width="867" height="597" alt="Screenshot 2026-05-06 221633" src="https://github.com/user-attachments/assets/7ed9dec8-821e-47b3-9f4e-3a07f3ed2a51" />

# Frontend Architecture

StudentMarket's frontend is built using FlutterFlow, a visual development platform that simplifies the creation of UI components and app pages, with an architecture designed for modularity, scalability, and team collaboration.

### Major Components

- Pages - Pages are different screens within the app, each designed with a layout and set of widgets to best suited for its function.

- Widgets - Flutterflow provides many useful widgets to build the interface with, the most important being:

Textfield - Allows users to input any text they want, like for a description, to chat between a seller/buyer, login information, etc

Buttons - Allows for users to delete or publish listings and navigate between pages

DropDown - Allows users to sort by specified category of a listing

ListingPreview - Allows users to see listings available and to see what listings they have published

### Libraries and Tools:
- Figma was used to approve of the initial designs and UI 
- Flutterflow was the main application used to construct the frontend of the app

# Backend Architecture

The backend of StudentMarket uses Firebase for authentication, data storage, app analytics, and A/B testing.

### Firebase Tools
- Firebase - The center of the backend, it provides the other features listed below.
- Firebase Authentication - Deals with signing in and account creation
- Firebase Databases & Storage - Stores all application data including user profiles, listings, chats, messages, ratings, and listing images.
- Firebase Analytics - Tracks user behavior and app interactions, including screen viewing, clicks, listing views, and user sign-ups.

### Third-party service
- GEMINI API - Third-party AI service used to generate responses to user prompts within the app.
- Hipolabs API - Third-party service that's used to generate names of universities.