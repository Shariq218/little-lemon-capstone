# Little Lemon Restaurant — Table Reservation Web App

A responsive React web application built for the Little Lemon Mediterranean restaurant, featuring weekly specials and an accessible, validated table booking system.

## Features
- **Semantic & Accessible HTML:** Built with `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, ARIA labels, and live status announcements.
- **Responsive Design:** Adapts cleanly across mobile and desktop viewports.
- **State-Driven Table Booking:** Parent `BookingPage` manages `availableTimes` state via `useReducer` and passes props down to the child `BookingForm` component.
- **Client-Side Validation:** Validates guest name, email format, reservation date, time slot, and party size (1–10 guests) with clear inline error alerts.
- **Unit Tests:** Automated test suite covering component rendering, state reducer logic, validation rules, and valid form submission.

## Setup & Running Locally
1. Clone the repository:
   ```bash
   git clone <your-github-repo-url>
   cd <repo-folder>