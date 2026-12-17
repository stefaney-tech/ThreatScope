# ThreatScope

**ThreatScope** is a decoupled full-stack **Software Asset Watchlist and Live Vulnerability Intelligence Dashboard**. It allows users to maintain an inventory of software assets, including vendors, products, and versions, in a local MySQL database and retrieve publicly available vulnerability information through the **CIRCL Vulnerability-Lookup API**.

The application combines a Laravel REST API backend with a Vue 3 Single Page Application (SPA). It provides software asset management, vulnerability scanning, CVE information retrieval, CVSS score extraction, and severity-based vulnerability classification.

---

## Table of Contents

1. [Key Features](#key-features)
2. [Technology Stack](#technology-stack)
3. [System Architecture](#system-architecture)
4. [Repository Structure](#repository-structure)
5. [Prerequisites](#prerequisites)
6. [Local Setup and Installation](#local-setup-and-installation)
7. [Database Schema](#database-schema)
8. [REST API Reference](#rest-api-reference)
9. [CVSS Severity Classification](#cvss-severity-classification)
10. [Using ThreatScope](#using-threatscope)
11. [Testing and Verification](#testing-and-verification)
12. [Troubleshooting](#troubleshooting)
13. [Security Considerations](#security-considerations)
14. [External Resources](#external-resources)

---

## Key Features

### 1. Software Asset Watchlist

ThreatScope provides software asset management functionality backed by a local MySQL database.

Users can:

- Add software assets to the watchlist.
- View registered software assets.
- Edit existing asset information.
- Delete software assets.
- Retire assets that are no longer actively monitored.
- Search and filter the asset list by available criteria.
- Initiate vulnerability scans for individual tracked assets.

Each asset records its vendor, product, version, and monitoring status.

### 2. Automatic Input Normalization

The Laravel backend uses Form Request validation to validate incoming asset information.

Vendor and product identifiers are normalized by trimming whitespace and converting values to lowercase. This helps maintain consistent identifiers when communicating with the external vulnerability service.

### 3. Live CIRCL Vulnerability Lookup

ThreatScope integrates with the CIRCL Vulnerability-Lookup API through the Laravel backend.

The application queries the endpoint:

`https://vulnerability.circl.lu/api/search/{vendor}/{product}`

The backend processes the returned vulnerability information and provides a normalized response for the frontend.

The scanner implementation includes handling for vulnerability records from different data formats, CVE deduplication, CVSS score extraction, and severity classification.

### 4. Ad-Hoc Quick Lookup

Users can search for vulnerabilities using a vendor and product combination without first registering the software asset in the local watchlist.

This provides a convenient way to investigate software products outside the currently tracked inventory.

### 5. CVSS Severity Classification

ThreatScope classifies vulnerability records according to their available CVSS scores.

The application supports the following severity categories:

- Critical
- High
- Medium
- Low
- Unknown

Severity information is presented through color-coded vulnerability cards and interactive severity filters.

### 6. Vulnerability Result Filtering

The dashboard provides severity filter controls that allow users to narrow displayed scan results.

The frontend also maintains scan state and caching through its Pinia scanner store.

### 7. Decoupled Full-Stack Architecture

The project is organized as a monorepo containing two separate application directories:

- `threatscope-backend`: Laravel REST API and database operations.
- `threatscope-frontend`: Vue 3 user interface and frontend application logic.

The two applications communicate through HTTP requests and JSON responses.

---

## Technology Stack

| Layer                 | Technology                 | Purpose                                    |
| --------------------- | -------------------------- | ------------------------------------------ |
| Backend               | PHP 8.3+                   | Server-side programming                    |
| Backend Framework     | Laravel                    | REST API and application logic             |
| ORM                   | Eloquent ORM               | Database operations                        |
| HTTP Client           | Laravel HTTP Client        | External API communication                 |
| Database              | MySQL                      | Persistent software asset storage          |
| Frontend              | Vue 3                      | User interface                             |
| Frontend Language     | JavaScript                 | Application logic                          |
| Build Tool            | Vite                       | Frontend development and production builds |
| State Management      | Pinia                      | Frontend application state                 |
| Routing               | Vue Router                 | Frontend navigation                        |
| HTTP Client           | Axios                      | Frontend-to-backend communication          |
| Styling               | Vanilla CSS                | Application styling                        |
| External Data Source  | CIRCL Vulnerability-Lookup | Public vulnerability information           |
| Dependency Management | Composer and npm           | Backend and frontend dependencies          |

---

## System Architecture

ThreatScope follows a decoupled client-server architecture.

```text
+-----------------------------------------+
|          Vue 3 Frontend (SPA)            |
|                                         |
|          http://localhost:5173          |
|                                         |
|  Dashboard | Asset Watchlist            |
|  Pinia | Vue Router | Axios | CSS        |
+--------------------+--------------------+
                     |
                     | HTTP Requests
                     | JSON Responses
                     | CORS
                     v
+-----------------------------------------+
|          Laravel REST API Backend       |
|                                         |
|       http://127.0.0.1:8000/api         |
|                                         |
|  AssetController | ScannerController    |
|  Form Requests | Eloquent ORM            |
+--------------------+--------------------+
                     |
          +----------+----------+
          |                     |
          v                     v
+----------------------+  +---------------------------+
|    MySQL Database    |  | CIRCL Vulnerability-Lookup|
|                      |  |                           |
|    threatscope_db    |  | https://vulnerability.    |
|                      |  | circl.lu                  |
|    Software Assets   |  |                           |
+----------------------+  +---------------------------+
```

### Frontend

The Vue 3 frontend provides the dashboard, asset watchlist, forms, tables, navigation, and vulnerability result displays.

Axios is used to communicate with the Laravel backend. Pinia manages asset and scanner application state.

### Backend

The Laravel backend handles asset management requests, input validation, database operations, and external vulnerability lookups.

The backend acts as the intermediary between the frontend, MySQL database, and CIRCL service.

### Database

MySQL stores software asset records managed through Laravel's Eloquent ORM.

### External Integration

CIRCL Vulnerability-Lookup provides vulnerability information. The backend processes the external response before returning results to the frontend.

---

## Repository Structure

```text
ThreatScope/
│
├── README.md
│
├── threatscope-backend/
│   ├── app/
│   │   ├── Http/
│   │   │   ├── Controllers/
│   │   │   │   ├── Api/
│   │   │   │   │   ├── AssetController.php
│   │   │   │   │   └── ScannerController.php
│   │   │   │   └── Controller.php
│   │   │   │
│   │   │   └── Requests/
│   │   │       ├── StoreAssetRequest.php
│   │   │       └── UpdateAssetRequest.php
│   │   │
│   │   ├── Models/
│   │   │   ├── Asset.php
│   │   │   └── User.php
│   │   │
│   │   └── Providers/
│   │
│   ├── bootstrap/
│   ├── config/
│   ├── database/
│   │   ├── factories/
│   │   ├── migrations/
│   │   └── seeders/
│   │       ├── AssetSeeder.php
│   │       └── DatabaseSeeder.php
│   │
│   ├── public/
│   ├── resources/
│   ├── routes/
│   │   ├── api.php
│   │   ├── console.php
│   │   └── web.php
│   │
│   ├── storage/
│   ├── tests/
│   ├── artisan
│   ├── composer.json
│   ├── composer.lock
│   ├── .env.example
│   └── phpunit.xml
│
└── threatscope-frontend/
    ├── public/
    │
    ├── src/
    │   ├── assets/
    │   │   └── style.css
    │   │
    │   ├── components/
    │   │   ├── AssetForm.vue
    │   │   ├── AssetList.vue
    │   │   └── VulnerabilityCard.vue
    │   │
    │   ├── router/
    │   │   └── index.js
    │   │
    │   ├── services/
    │   │   └── api.js
    │   │
    │   ├── stores/
    │   │   ├── assetStore.js
    │   │   └── scannerStore.js
    │   │
    │   ├── views/
    │   │   ├── DashboardView.vue
    │   │   └── ManageAssetsView.vue
    │   │
    │   ├── App.vue
    │   └── main.js
    │
    ├── index.html
    ├── package.json
    ├── package-lock.json
    ├── vite.config.js
    └── .env.example
```

The structure above highlights the main application files. Additional Laravel and Vue configuration files are included in their respective directories.

---

## Prerequisites

Install the following software before setting up ThreatScope:

- **PHP 8.3 or a compatible version** satisfying the backend Composer requirement.
- **Composer** for PHP dependency management.
- **MySQL** for the application database.
- **Node.js 22.18.x or compatible Node.js version** satisfying the frontend engine requirement (`^22.18.0 || >=24.12.0`).
- **npm** for JavaScript dependency management.
- **Git** for repository management.
- A modern web browser.

For local development on Windows, Laragon or XAMPP can be used to run MySQL and provide a PHP development environment.

---

## Local Setup and Installation

### 1. Clone the Repository

Open a terminal and execute:

```bash
git clone https://github.com/stefaney-tech/ThreatScope.git
```

Navigate to the project directory:

```bash
cd ThreatScope
```

### 2. Backend Setup

Navigate to the Laravel backend:

```bash
cd threatscope-backend
```

Install the PHP dependencies:

```bash
composer install
```

Create a local environment file from the example.

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

**Git Bash, macOS, or Linux:**

```bash
cp .env.example .env
```

Generate the Laravel application key:

```bash
php artisan key:generate
```

### 3. Configure the Database

Start your local MySQL server.

Using phpMyAdmin, HeidiSQL, or a MySQL client, create the database:

```sql
CREATE DATABASE threatscope_db;
```

Open `threatscope-backend/.env` and configure the database connection using your local MySQL credentials:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=threatscope_db
DB_USERNAME=root
DB_PASSWORD=
```

Adjust the username, password, host, and port according to your MySQL installation.

Do not commit your actual `.env` file.

### 4. Configure CORS

The Laravel backend must allow requests from the local Vue development server.

Check `threatscope-backend/config/cors.php` and ensure that its configuration permits the frontend origin.

For example:

```php
'paths' => ['api/*', 'sanctum/csrf-cookie'],
'allowed_methods' => ['*'],
'allowed_origins' => [
    'http://localhost:5173',
    'http://127.0.0.1:5173',
],
'allowed_headers' => ['*'],
```

Retain any other required settings already present in your configuration.

### 5. Run Database Migrations and Seeders

Clear the Laravel configuration cache:

```bash
php artisan optimize:clear
```

Run the database migrations:

```bash
php artisan migrate
```

To insert the project's configured sample data, run:

```bash
php artisan db:seed
```

Alternatively, on a new and disposable development database, run:

```bash
php artisan migrate --seed
```

Do not repeatedly execute seeders unless they are designed to avoid duplicate records.

### 6. Start the Laravel Backend

From `threatscope-backend`, run:

```bash
php artisan serve
```

The backend development server will normally be available at:

**http://127.0.0.1:8000**

Keep this terminal open.

### 7. Frontend Setup

Open a second terminal and navigate to the frontend directory from the project root:

```bash
cd threatscope-frontend
```

Install the exact dependency versions recorded in the lockfile:

```bash
npm ci
```

The frontend API service should point to the local Laravel backend.

If the project uses the following environment variable, create `threatscope-frontend/.env`:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000/api
```

Check `src/services/api.js` and the frontend `.env.example` to confirm the expected variable name and default API URL.

### 8. Start the Vue Frontend

Run:

```bash
npm run dev
```

Vite will normally serve the application at:

**http://localhost:5173**

Open the URL in your browser.

The Asset Watchlist page is available at:

**http://localhost:5173/assets**

Both the Laravel backend and Vue frontend must be running for the complete application workflow.

---

## Database Schema

### Table: `assets`

The `assets` table stores the software products registered in the ThreatScope watchlist.

| Column       | Type            | Description                                        |
| ------------ | --------------- | -------------------------------------------------- |
| `id`         | BIGINT UNSIGNED | Primary key and unique asset identifier            |
| `vendor`     | VARCHAR(255)    | Software vendor identifier                         |
| `product`    | VARCHAR(255)    | Software product identifier                        |
| `version`    | VARCHAR(255)    | Recorded software version                          |
| `status`     | ENUM            | Asset monitoring status, such as Active or Retired |
| `created_at` | TIMESTAMP       | Record creation timestamp                          |
| `updated_at` | TIMESTAMP       | Last modification timestamp                        |

The exact column definitions, defaults, and constraints are determined by the migration in:

`threatscope-backend/database/migrations/`

### CIRCL Identifier Compatibility

For vulnerability lookups, use vendor and product identifiers compatible with the CIRCL service.

Examples include:

| Vendor      | Product       | Example              |
| ----------- | ------------- | -------------------- |
| `microsoft` | `windows_10`  | Microsoft Windows 10 |
| `apache`    | `http_server` | Apache HTTP Server   |
| `php`       | `php`         | PHP                  |
| `oracle`    | `mysql`       | MySQL                |

Lowercase identifiers and underscores are used for multi-word identifiers where appropriate.

---

## REST API Reference

The Laravel backend exposes API routes consumed by the Vue frontend.

**Base URL:**

```text
http://127.0.0.1:8000/api
```

For JSON requests, include:

```http
Accept: application/json
Content-Type: application/json
```

### 1. Asset Watchlist API

| Method | Endpoint       | Description                      |
| ------ | -------------- | -------------------------------- |
| GET    | `/assets`      | Retrieve tracked software assets |
| POST   | `/assets`      | Create a software asset          |
| GET    | `/assets/{id}` | Retrieve a specific asset        |
| PUT    | `/assets/{id}` | Update an existing asset         |
| PATCH  | `/assets/{id}` | Partially update an asset        |
| DELETE | `/assets/{id}` | Delete an asset                  |

These endpoints provide the standard Create, Read, Update, and Delete operations for software asset records.

#### Example: Create an Asset

**Request:**

```http
POST /api/assets
```

**JSON Body:**

```json
{
  "vendor": "apache",
  "product": "http_server",
  "version": "2.4.59",
  "status": "Active"
}
```

The backend validates and normalizes the submitted asset information before processing the request.

### 2. Vulnerability Scanner API

The scanner provides vulnerability lookup functionality for registered assets and ad-hoc searches.

| Method | Endpoint                                  | Description              |
| ------ | ----------------------------------------- | ------------------------ |
| GET    | `/assets/{id}/scan`                       | Scan a registered asset  |
| GET    | `/scan?vendor={vendor}&product={product}` | Perform an ad-hoc lookup |

The actual registered routes should be checked in:

`threatscope-backend/routes/api.php`

To inspect the routes available in your installation, run:

```bash
php artisan route:list --path=api
```

#### Example: Ad-Hoc Lookup

```http
GET /api/scan?vendor=laravel&product=framework
```

The backend uses the supplied vendor and product identifiers to query the external CIRCL service.

### 3. Example Vulnerability Response

The following JSON illustrates the normalized response structure used to represent vulnerability information. Values are examples and are not guaranteed to match current live API results.

```json
{
  "query": {
    "vendor": "php",
    "product": "php",
    "endpoint": "https://vulnerability.circl.lu/api/search/php/php"
  },
  "summary": {
    "total": 1,
    "critical": 1,
    "high": 0,
    "medium": 0,
    "low": 0,
    "unknown": 0
  },
  "vulnerabilities": [
    {
      "cve_id": "CVE-2024-4577",
      "cvss_score": 9.8,
      "severity": "Critical",
      "summary": "Example vulnerability description.",
      "published": "2024-06-06",
      "source": "cvelistv5",
      "url": "https://vulnerability.circl.lu/vuln/CVE-2024-4577"
    }
  ]
}
```

The exact response fields and values depend on the backend implementation and the data returned by CIRCL.

---

## CVSS Severity Classification

ThreatScope uses CVSS scores to categorize vulnerabilities into severity levels.

| Severity     | CVSS Score Range        |
| ------------ | ----------------------- |
| **Critical** | 9.0–10.0                |
| **High**     | 7.0–8.9                 |
| **Medium**   | 4.0–6.9                 |
| **Low**      | 0.1–3.9                 |
| **Unknown**  | No available CVSS score |

The frontend displays severity classifications through color-coded vulnerability cards and filter controls.

The classification is based on the available score. Records without a usable CVSS score are categorized as Unknown.

---

## Using ThreatScope

### 1. Dashboard

Open:

```text
http://localhost:5173/
```

The Threat Dashboard provides an overview of the tracked software inventory and vulnerability lookup functionality.

It includes asset summary metrics, watchlist targets, Quick Lookup, and vulnerability scan results.

### 2. Asset Watchlist

Open:

```text
http://localhost:5173/assets
```

The Asset Watchlist provides the software inventory management interface.

Users can add software assets, search and filter existing records, edit asset information, delete records, and initiate individual scans.

### 3. Add a Software Asset

Enter the required information:

- Vendor
- Product
- Version
- Status

Select **Add to Watchlist** to submit the asset to the backend.

### 4. Scan a Tracked Asset

Select the **Scan** action for an asset in the watchlist.

The backend uses the asset's vendor and product identifiers to retrieve available vulnerability information from CIRCL.

### 5. Perform a Quick Lookup

Use the dashboard's Quick Lookup form.

Enter the vendor and product identifiers, then select **Search CIRCL**.

The application displays the vulnerability records returned by the backend.

### 6. Review Vulnerability Results

Review the CVE identifier, description, available CVSS score, severity classification, publication date, and advisory link.

Use the severity filters to narrow the displayed results.

---

## Testing and Verification

The following checks are recommended when evaluating the application.

### Frontend Build Verification

From the frontend directory:

```bash
npm run build
```

This checks whether Vite can compile the frontend application for production.

### Backend Route Verification

From the backend directory:

```bash
php artisan route:list --path=api
```

This displays the registered API routes.

### Database Verification

Check the migration status:

```bash
php artisan migrate:status
```

Confirm that Laravel can connect to the configured MySQL database.

### CRUD Verification

Use a disposable test asset to verify the complete asset management workflow:

1. Create a new software asset.
2. Confirm that it appears in the watchlist.
3. Refresh the page and confirm that it remains.
4. Edit the asset's information.
5. Confirm that the changes persist after refreshing.
6. Delete the test asset.
7. Confirm that it no longer appears.
8. Check the database to verify that the operations were persisted.

### External API Verification

Perform an ad-hoc lookup using a valid vendor and product identifier.

Check that:

- The Laravel backend can reach CIRCL.
- The response is processed successfully.
- Available CVE information appears in the frontend.
- CVSS scores and severity classifications are displayed when available.
- The application handles unsuccessful requests or unavailable external services appropriately.

**Note:** A successful frontend build does not by itself verify database connectivity or complete end-to-end CRUD functionality. These should be tested against a running backend and database.

---

## Troubleshooting

### 1. Laravel Attempts to Use SQLite

Check the backend `.env` file and ensure that the database connection is set to MySQL:

```env
DB_CONNECTION=mysql
```

Then clear the cached configuration:

```bash
php artisan optimize:clear
```

Try the migration again:

```bash
php artisan migrate
```

### 2. MySQL Access Denied

If you receive:

```text
SQLSTATE[HY000] [1045] Access denied
```

Check the database username and password in `.env`.

Also confirm that MySQL is running and that the configured port is correct.

### 3. Frontend Cannot Connect to Laravel

Check that:

- The Laravel server is running at the configured backend address.
- The frontend API base URL is correct.
- The Laravel CORS configuration permits `http://localhost:5173`.
- The browser's developer console and Network tab do not show failed requests.

After modifying Laravel configuration, run:

```bash
php artisan optimize:clear
```

Restart the Laravel development server if necessary.

### 4. CIRCL API Request Fails

Check that:

- The computer has an active internet connection.
- The vendor and product identifiers are valid.
- The CIRCL service is reachable.
- PHP can make outgoing HTTP requests.
- The backend handles external request errors appropriately.

### 5. SSL Certificate Error on Windows

If PHP cURL reports a certificate verification error, configure PHP to use a valid CA certificate bundle.

For example, in the active `php.ini`:

```ini
curl.cainfo = "C:\path\to\cacert.pem"
openssl.cafile = "C:\path\to\cacert.pem"
```

Replace the example path with the actual location of your CA certificate bundle, then restart the PHP development server.

### 6. Frontend Dependencies or Build Errors

From the frontend directory, reinstall dependencies using the lockfile:

```bash
npm ci
```

Then try:

```bash
npm run build
```

---

## Security Considerations

- Never commit actual `.env` files.
- Keep database credentials and Laravel application keys private.
- Commit sanitized `.env.example` files instead.
- Exclude `vendor/` and `node_modules/` from the repository.
- Validate incoming data on the backend.
- Do not expose database credentials or private backend configuration in frontend code.
- Use appropriate production settings before deployment.
- Review vulnerability advisories before determining whether a particular installed software version is affected.
- Do not assume that a vendor/product lookup alone confirms that a specific installed version is vulnerable.

---

## External Resources

- **GitHub Repository:** https://github.com/stefaney-tech/ThreatScope
- **CIRCL Vulnerability-Lookup:** https://vulnerability.circl.lu/
- **Laravel Documentation:** https://laravel.com/docs
- **Vue.js Documentation:** https://vuejs.org/guide/
- **Vite Documentation:** https://vite.dev/guide/
- **PHP Documentation:** https://www.php.net/docs.php
- **MySQL Documentation:** https://dev.mysql.com/doc/

---

## Project Information

**Project Name:** ThreatScope  
**Project Type:** Full-Stack Web Application  
**Course:** IT 109 – System Integration and Architecture 1  
**Academic Year:** 2026–2027  
**Semester:** First Semester

**ThreatScope — Software Asset Watchlist and Vulnerability Intelligence Dashboard.**
