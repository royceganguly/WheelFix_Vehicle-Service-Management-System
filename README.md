# WheelFix

A vehicle repair marketplace and service management web app. Customers post repair jobs with their location, nearby mechanics send quotes, and an admin oversees mechanics, requests, attendance, feedback and platform fee payments.

**Live demo:** https://wheelfix.netlify.app

This is a learning/demo project. No real payments are processed.

## Features

**Customers**
- Post a repair job with vehicle details, a problem description and GPS location
- Receive quotes from nearby mechanics, compare them with a price breakdown and accept one
- Submit feedback

**Mechanics**
- See open jobs near them, filtered by distance (5, 10, 20 or 50 km) using GPS and the Haversine formula
- Send quotes with a live preview of their earnings after the platform fee
- Update the status of assigned jobs, view attendance and salary, and submit proof of payment for platform fees

**Admin**
- Dashboard with customer, mechanic and request counts and platform earnings
- Manage customers and mechanics (add, approve, set salary, delete)
- Manage service requests and view all quotes, with the option to force-assign a mechanic
- Record mechanic attendance, review feedback, set up the platform bank details and approve or reject fee payments

**General**
- Role-based interface (customer, mechanic, admin)
- In-app notifications with an unread badge and toast alerts
- Live updates across users using Supabase Realtime
- Business rules: 15% platform fee on each job and a 1% service fee paid by the customer

## Tech
- Front end: HTML, CSS and vanilla JavaScript (single `index.html`)
- Back end: [Supabase](https://supabase.com) (Postgres, Auth and Realtime)
- Hosting: Netlify

## Run it yourself
The database setup script isn't included in this repository, so this repo is a front-end showcase. To build your own copy you would:
1. Create a free Supabase project and set up the tables the app uses.
2. In Supabase Authentication settings, turn off "Confirm email".
3. Open `index.html` and set `SUPABASE_URL` and `SUPABASE_KEY` (the **publishable** key, never the secret key) near the top of the script.
4. Open `index.html` in a browser or host it on Netlify.

## Notes
- Usernames are converted into login emails behind the scenes, so users sign in with a username and password.
- Fee calculations happen in the browser in this demo version. A production version would calculate them on the server.
