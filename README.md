# qonline

A virtual hospital queue. Patients register, choose a hospital and doctor, pick a time and get a **QR code**. Staff scan it to confirm arrival. When an emergency comes in, the queue shifts and every waiting patient is notified.

**Live demo: https://qonline.rf.gd**

> This is a university project. All hospitals, doctors and patients are fictional. Please do not enter real health data.

## Features

- **Patients:** register, fill in a health profile, search and filter institutions (area, public or private, specialty, doctor), book a time slot, get a QR code, cancel visits, see delay notices.
- **Staff:** see today's, tomorrow's or all upcoming queues for their hospital, scan or type a QR code to confirm arrival, see patient health info, mark visits done, add emergency patients.
- **Emergencies:** doctors on emergency call can take emergency patients. The patient goes first, everyone else is moved back and gets a notice with a new expected time.
- **Privacy:** health details are encrypted in the database, and registration requires accepting the Privacy Policy and Terms.

## Tech stack

| Part | Technology |
|---|---|
| Backend | Laravel (PHP), Sanctum tokens, MySQL or SQLite |
| Frontend | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Lucide icons |
| QR codes | `qrcode.react` (create), `html5-qrcode` (scan) |

## Folders

```
qonline-api/       Laravel backend (API, database, queue logic) with the built website included
                   (public/assets and resources/views/app.blade.php)
qonline-web-ts/    React + TypeScript source code of the website (only needed to edit the frontend)
```

## What to install first

- [PHP 8.2 or newer](https://www.php.net/downloads) (or [XAMPP](https://www.apachefriends.org/), which includes PHP and MySQL)
- [Composer](https://getcomposer.org/)
- [Node.js 20.19 or newer](https://nodejs.org/) (**only** if you want to edit the frontend)
- [Git](https://git-scm.com/)

If you use XAMPP, open `C:\xampp\php\php.ini` and remove the `;` before `extension=zip`, otherwise Composer may fail.

## Run it on your computer

The website is **already built and included inside `qonline-api`**, and Laravel serves it. **You only need to run the backend.** You do not need Node.js or `npm`, and you do not need to run the frontend. If you want to run or edit the frontend separately, see [Optional: edit the frontend](#optional-edit-the-frontend) below.

```
cd qonline-api
composer install
copy .env.example .env
php artisan key:generate
```

(On macOS or Linux use `cp` instead of `copy`.)

By default the project uses **SQLite**, so no database setup is needed. To use MySQL (for example with XAMPP) instead, start MySQL and change these lines in `.env`:

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=qonline
DB_USERNAME=root
DB_PASSWORD=
```

Then create the tables and the sample data, and start the server:

```
php artisan migrate --seed
php artisan serve
```

If it asks to create the database, answer **yes**. Then open **http://127.0.0.1:8000** in your browser. That's the whole website.

### Optional: edit the frontend

Only do this if you want to run the frontend in development mode or change the React code in `qonline-web-ts`. Keep the backend running and open a second terminal:

```
cd qonline-web-ts
npm install
npm run dev
```

Open the address it prints, usually http://localhost:5173. Requests to `/api` are forwarded to the backend automatically.

To update the built copy that Laravel serves, run `npm run build` and then:

- copy `dist/assets` into `qonline-api/public/assets` (replace the old folder)
- copy `dist/index.html` to `qonline-api/resources/views/app.blade.php` (replace the old file)

## Demo logins

Password for all accounts: `password`

| Role | Email |
|---|---|
| Patient | `patient1@qonline.test` (up to `patient30`) |
| Staff | `staff1@qonline.test` (up to `staff12`, one per hospital) |

Staff can only manage the hospital they belong to. You can also register your own patient account.

## Trying the QR check-in

1. Open http://127.0.0.1:8000 and log in as a patient (second device or browser) and book a visit for **today** with a doctor from the hospital of `staff1`.
2. The patient dashboard shows a QR code and its text code.
3. Log in as `staff1@qonline.test`, click **Scan QR code**, and point the camera at the QR code. You can also type the text code.
4. The visit becomes "Arrival confirmed".
5. As staff, add an emergency patient for a doctor on call. Waiting patients get a delay notice within about 10 seconds.

The camera only works on `localhost` or over HTTPS.

### Demo mode

Booking only offers times between 08:00 and 16:00 that have not passed. To demo at any time of day, add this to `qonline-api/.env`:

```
DEMO_MODE=true
```

Today's slots then stay available until 23:00. Remove the line, or set it to `false`, to turn it off.

## How it works

- React talks to Laravel through JSON requests to `/api/...`, using a Sanctum login token.
- Every booking gets a random token, saved in the `visits` table. The QR code is that token drawn as a picture. When staff scan it, the server looks it up and checks the hospital, the date and the status.
- Queue order is: emergencies first, then appointment time. Delay estimates add the doctor's visit length for each emergency that day.
- The patient pages refresh every 10 seconds, so notices appear without reloading.

## Deployment

The live site runs on free hosting: the React build is served by Laravel from one domain. This is suitable for demos only, not for real patient data.

## Author

Made as a university project by Ali Bandić, Hamza Šestić, Alen Kajević.

© 2026 qonline. All rights reserved.
