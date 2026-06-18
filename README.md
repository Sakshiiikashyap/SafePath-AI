# SafePath AI 🚨🛡️

### AI-Powered Women's Safety Route Planner using Machine Learning and Google Gemini

## Overview

SafePath AI is an intelligent route planning system designed to prioritize **women's safety** during travel. Unlike traditional navigation applications that focus only on distance and travel time, SafePath AI evaluates multiple routes based on safety-related factors and recommends the safest option.

The system combines **Machine Learning**, **Google Maps Platform**, and **Google Gemini** to provide route safety scores and AI-generated safety insights.

---

## Problem Statement

Millions of women travel daily for work, education, and personal activities. Existing navigation applications optimize for the shortest or fastest routes but do not consider safety-related factors such as:

* Availability of nearby police stations
* Accessibility to hospitals
* Lighting conditions
* Crowd density
* Time of travel
* Road characteristics

As a result, users may unknowingly select routes that are efficient but potentially unsafe.

---

## Proposed Solution

SafePath AI analyzes multiple route options and recommends the safest route using a hybrid AI approach.

### Workflow

1. User enters source and destination.
2. Google Maps generates multiple routes.
3. Safety-related features are extracted.
4. Machine Learning model predicts a safety score.
5. Gemini generates human-readable safety recommendations.
6. User receives the safest route along with safety insights.

---

## Features

### Route Safety Prediction

Predicts route safety scores on a scale of 0–100.

### AI-Powered Safety Recommendations

Google Gemini explains why a route is safer and provides travel recommendations.

### Emergency Facilities Detection

Identifies nearby:

* Police Stations
* Hospitals
* Metro Stations

### Night Travel Mode

Automatically prioritizes safer routes during nighttime travel.

### SOS Assistance

Allows users to quickly share location and contact emergency services.

---

## Architecture

```text
Frontend (React + Tailwind CSS)
            │
            ▼
Backend (Node.js + Express)
            │
            ▼
Google Maps Platform APIs
            │
            ▼
Feature Engineering Layer
            │
            ▼
Random Forest ML Model
            │
            ▼
Safety Score Prediction
            │
            ▼
Google Gemini API
            │
            ▼
Safety Insights & Recommendations
            │
            ▼
Firestore Database
```

## Machine Learning Component

### Input Features

| Feature         | Description                       |
| --------------- | --------------------------------- |
| Distance        | Route distance                    |
| Travel Time     | Estimated travel time             |
| Police Stations | Number of nearby police stations  |
| Hospitals       | Number of nearby hospitals        |
| Metro Stations  | Number of nearby metro stations   |
| Crowd Density   | Estimated crowd activity          |
| Lighting Score  | Area lighting quality             |
| Time of Day     | Day or Night                      |
| Road Type       | Highway, Main Road, Internal Road |

### Model

* Random Forest Regressor
* Scikit-Learn
* Python

### Output

* Safety Score (0–100)

---

## Google AI Technologies Used

### Google Gemini API

Used for:

* Route safety explanations
* Personalized travel recommendations
* Safety alerts
* Emergency guidance

### Vertex AI

Used for:

* AI model orchestration
* Generative AI workflow integration

### Google Maps Platform

Used for:

* Route generation
* Distance calculations
* Nearby places search

### Firebase Authentication

Used for:

* Secure user login

### Cloud Firestore

Used for:

* User data storage
* Emergency contacts
* Saved routes

### Cloud Run

Used for:

* Backend deployment

### Firebase Hosting

Used for:

* Frontend deployment

---

## Tech Stack

### Frontend

* React.js
* Tailwind CSS
* Google Maps JavaScript API

### Backend

* Node.js
* Express.js

### Database

* Firebase Firestore

### Machine Learning

* Python
* Pandas
* NumPy
* Scikit-Learn

### Generative AI

* Google Gemini API
* Vertex AI

---

## Future Enhancements

* Real-time safety reporting
* Community-driven safety feedback
* Crime data integration
* AI-powered emergency detection
* Voice-enabled safety assistant
* Multilingual support

---

## Impact

SafePath AI demonstrates how Machine Learning and Generative AI can be combined to create socially impactful applications. By integrating route intelligence, safety analytics, and AI-generated recommendations, the project aims to make everyday travel safer and more informed for women.

---

## Author

**Sakshi Kashyap**

B.Tech Computer Science Student
Machine Learning | NLP | Generative AI | Web Development

---

## License

This project is developed for educational and research purposes.
