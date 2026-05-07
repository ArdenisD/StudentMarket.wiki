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

# Backend Architecture

The backend of StudentMarket uses Firebase for authentication, data storage, app analytics, and A/B testing.

### Firebase Tools



