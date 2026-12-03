# GeoRescue
### Disaster Management Information System

<p align="center">
  <strong>Interactive Mapping & Location-Based Disaster Management Platform</strong>
</p>

<p align="center">
  A web-based disaster management information system designed to support the management, monitoring, and visualization of disaster-related information through an interactive map.
</p>

---

## Overview

**GeoRescue** is a web-based Disaster Management Information System developed to support the management of disaster-related information, evacuation resources, and logistics distribution.

The application integrates disaster data management with an interactive mapping system, allowing users to explore nearby evacuation posts, vital facilities, logistics locations, and disaster information based on their current or manually selected location.

GeoRescue is designed to provide easier access to disaster management information through a centralized and location-based platform.


## Application Preview

### 1. Admin Dashboard

The GeoRescue dashboard provides an overview of disaster management information, displaying key statistics and visual summaries to help administrators monitor disaster-related data and application activities.

![GeoRescue Admin Dashboard](image/dashboard%20admin.png)

### 2. Dynamic Data Entry Form

GeoRescue features a centralized dynamic data entry form that allows administrators to select different data categories, including disasters, evacuation posts, vital facilities, and logistics distribution. The form provides relevant input fields based on the selected category, along with geographic location information.

![GeoRescue Dynamic Data Entry Form](image/Dynamic%20Data%20Entry%20Form.png)

### 3. User Navigation & Interactive Map

The user navigation interface provides an interactive map that visualizes disaster-related locations, including evacuation posts, vital facilities, logistics distribution points, and disaster locations. Users can filter map layers and explore available resources around their selected location.

![GeoRescue User Navigation](image/user%20maps.png)

### 4. Automatic & Manual User Location

GeoRescue supports two methods of determining user location. Users can automatically detect their current position by granting browser geolocation permission or manually select a location on the map. The system uses the selected coordinates to identify nearby disaster management resources and display their distances.

![GeoRescue User Location](image/user%20location.png)

## Key Features

### 1. User Navigation & Geolocation

GeoRescue provides location-based navigation to help users discover nearby disaster management resources.

- **Automatic Geolocation:** Detects the user's current position through browser location permissions.
- **Manual Location Selection:** Allows users to manually specify their location on the map.
- **Nearby Location Discovery:** Displays nearby evacuation posts, vital facilities, logistics warehouses, and other relevant locations.
- **Distance Information:** Displays the distance between the user's selected position and nearby resources.
- **Interactive Map:** Visualizes the user's position and surrounding disaster management resources.
- **Location-Based Reference:** Uses the user's current or manually selected location as the reference point for nearby location discovery.

### 2. Interactive Map & Layer Filtering

The map provides several information layers that users can explore:

- Evacuation Posts
- Vital Facilities
- Logistics Distribution
- Disaster Locations

Users can enable or explore different layers to view relevant information on the map.

### 3. Disaster Data Management

Provides functionality to manage disaster-related information, including:

- View disaster records.
- Add new disaster information.
- Update existing records.
- Delete disaster records.
- Retrieve disaster data for visualization.

### Dynamic Data Entry Form

GeoRescue provides a dynamic data entry interface that allows administrators to manage different categories of disaster-related information through a centralized form.

Instead of accessing separate input interfaces for every data category, administrators can select the desired data type from a dropdown menu.

**Available Data Categories:**
- Disaster (Bencana)
- Evacuation Posts (Posko)
- Vital Facilities (Fasilitas Vital)
- Logistics Distribution (Distribusi Logistik)

**Form Capabilities:**
- Dynamic data category selection.
- Category-based data input.
- Regional selection through district and village fields.
- Disaster vulnerability level selection.
- Status management.
- Geographic coordinate input (longitude and latitude).
- Map-based location visualization.

This feature provides a more centralized approach to managing different types of disaster-related information within the administration interface.

### 4. Evacuation Post Management

Supports the management of evacuation post information.

- View evacuation post locations.
- Add evacuation posts.
- Update evacuation post information.
- Delete evacuation post records.
- Display evacuation post locations on the map.

### 5. Evacuation Route Management

Provides functionality for managing evacuation route information.

- Add evacuation route data.
- Update route information.
- Delete route records.
- Display evacuation routes through geographic data.

### 6. Vital Facilities Management

Manages information about important facilities that may support disaster response and emergency management.

### 7. Logistics Distribution Management

Supports the management of logistics distribution routes and related location information.

### 8. Disaster Mitigation Information

Provides access to disaster mitigation information through the application interface.

### 9. Regional API

Provides regional data endpoints for retrieving district and village information to support location-related features.

### 10. Authentication & User Access

Includes authentication functionality to support controlled access to application features.

- Login
- Logout
- Session management
- Password change

---

## Technology Stack

| Technology | Purpose |
|---|---|
| PHP | Backend programming language |
| Laravel | Backend framework |
| MySQL | Relational database |
| JavaScript | Interactive functionality |
| Tailwind | Frontend templating |
| CSS | User interface styling |
| Vite | Frontend asset bundling |
| Leaflet.js | Interactive map visualization |
| OpenStreetMap | Map tile data |
| Browser Geolocation API | Automatic user location detection |

---

## Application Architecture

GeoRescue uses a Laravel-based full-stack architecture.

- **Frontend:** Tailwind templates, CSS, and JavaScript.
- **Backend:** Laravel controllers, routes, and application logic.
- **Database:** MySQL for storing application data.
- **Mapping:** Leaflet.js integrated with OpenStreetMap.
- **Geolocation:** Browser Geolocation API for retrieving the user's location.

The frontend and backend are integrated within a single Laravel application.

---

## Project Structure

```text
GeoRescue/
│
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   └── Middleware/
│   └── Models/
│
├── bootstrap/
├── config/
├── database/
│   ├── migrations/
│   └── seeders/
│
├── public/
├── resources/
│   ├── css/
│   ├── js/
│   └── views/
│
├── routes/
│   └── web.php
│
├── storage/
├── tests/
│
├── screenshots/
│
├── .env.example
├── artisan
├── composer.json
├── composer.lock
├── package.json
├── package-lock.json
└── vite.config.js
```

---

## Installation & Setup

Follow these steps to run GeoRescue locally.

### Prerequisites

Make sure the following tools are installed:

- PHP
- Composer
- Node.js and npm
- MySQL
- Git

### 1. Clone Repository

```bash
git clone https://github.com/febbywj/GeoRescue.git
```

### 2. Navigate to Project Directory

```bash
cd GeoRescue
```

### 3. Install PHP Dependencies

```bash
composer install
```

### 4. Install Frontend Dependencies

```bash
npm install
```

### 5. Configure Environment

Copy the example environment file:

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

Configure your database credentials in the `.env` file:

```env
APP_NAME=GeoRescue
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=georescue
DB_USERNAME=root
DB_PASSWORD=
```

Create a MySQL database named `georescue` before running the migrations.

### 6. Generate Application Key

```bash
php artisan key:generate
```

### 7. Run Database Migrations

```bash
php artisan migrate
```

If the project includes database seeders, run them using:

```bash
php artisan db:seed
```

### 8. Build Frontend Assets

```bash
npm run build
```

### 9. Start Development Server

```bash
php artisan serve
```

Open the application in your browser:

```text
http://127.0.0.1:8000
```

---

## Location Permission

To use automatic geolocation, users must allow location access through their browser.

The browser may require a secure HTTPS connection for geolocation functionality. Localhost is also supported for local development.

If location permission is denied, users can use the manual location selection feature instead.

---

## Project Status

**Status: In Development**

GeoRescue was developed as part of a collaborative academic project.

The application contains several integrated disaster management and location-based navigation features. Some components may still be undergoing development and refinement.

---

## Future Improvements

Potential improvements for future development include:

- Real-time disaster information updates.
- Improved location-based recommendations.
- Route navigation to nearby evacuation posts.
- Enhanced mobile responsiveness.
- More comprehensive disaster information visualization.
- Improved data integration and system performance.

---

<p align="center">
  <strong>GeoRescue</strong><br>
  Disaster Management Information System
</p>
