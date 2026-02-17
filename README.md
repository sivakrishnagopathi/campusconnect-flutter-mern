# campusconnect-flutter-mern
# CampusConnect (Flutter + GetX + MERN)

Cross-platform placement drive app built with Flutter (GetX) + Node/Express + MongoDB.

## Demo
- Video: <add link>
- APK: <add link>
- Postman Collection: postman/CampusConnect.postman_collection.json

## Tech Stack
- Flutter, Dart, GetX
- Node.js, Express.js
- MongoDB, Mongoose
- JWT Authentication
- Dio (API integration)

## Features
- Figma to pixel-perfect UI (responsive)
- Login/Signup (JWT auth)
- Drives list (pagination + search)
- Drive details + Apply
- My Applications
- Admin: Create/Edit/Delete drive
- Error handling + loaders + retry

## Screenshots
Add images inside /docs and link them here:
- docs/login.png
- docs/home.png
- docs/details.png
- docs/admin_create.png

## API Endpoints (Backend)
Auth:
- POST /api/auth/register
- POST /api/auth/login
- GET /api/auth/me

Drives:
- GET /api/drives?page=&limit=&search=
- GET /api/drives/:id
- POST /api/drives (admin)
- PUT /api/drives/:id (admin)
- DELETE /api/drives/:id (admin)

Applications:
- POST /api/applications
- GET /api/applications/my
- GET /api/applications (admin)

## How to Run Locally

### Backend
cd server
cp .env.example .env
npm install
npm run dev

### Mobile
cd mobile
flutter pub get
flutter run
