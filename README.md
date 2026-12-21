# Hotel Pro - Multi-Hotel Management Software

Hotel Pro is a complete hotel management system built with PHP 8.3 and Laravel on MariaDB or MySQL, sold with full source code by Coderobotics. It lets one owner run one or more hotels from a single installation and covers reservations, front desk, billing, housekeeping, maintenance, staff and payroll, restaurants, bars and laundry, airport and station transfers, and reports. Each night of each room or bed is stored as its own record with a unique key, so nothing can be booked twice. Bills are never edited: wrong lines are reversed and issued invoices are corrected with credit notes. An automatic night audit closes each business day. Each hotel gets a public website page with online booking, Stripe, PayPal and Razorpay payments, and a booking page for each guest, where guests can also ask for a pick-up. Restaurant and bar orders send tickets to kitchen and bar screens. Service orders and transfers can be added to the guest's bill or paid on the spot. The system also includes guest emails each hotel can edit, role-based sign-ins, encrypted payment keys and guest identity numbers, scheduled backups and a System health page. Hotel Pro suits independent hotels, hotel groups, hostels, resorts and developers building hotel software for clients.

<img src="https://www.coderobotics.com/frontend/assets/icon/hotelpro_php_hotel_management_script.jpg">

Hotel Pro is a complete hotel management system for one owner running one or more hotels, built with PHP 8.3 and Laravel on MariaDB/MySQL. It covers reservations, front desk, billing, housekeeping, maintenance, staff and payroll, restaurants, bars and laundry, airport and station transfers, and reports. Each hotel also gets a public website with online booking, Stripe/PayPal/Razorpay payments and a booking page for each guest. Owners, managers, front desk and service staff each sign in with their own role.

Hotel Pro – Multi-Hotel Management System with Online Booking, Front Desk, Billing, POS and Payroll (PHP Laravel). Many hotels still run on separate tools: one for bookings, another for restaurant bills, a spreadsheet for staff hours and phone calls for airport pick-ups. That leads to double bookings, missed charges and figures nobody can check. Hotel Pro puts every department of one or more hotels in a single system. Rooms can never be booked twice, bills can never be quietly edited, and service orders and transfers go straight onto the guest's bill. You get the complete source code, so you can run it for your own hotels or set it up for hotel clients.

What You Get
 
Multi-Hotel Management – One owner runs one or more hotels from a single installation, and each hotel has its own setup, services, emails and website page.
Reservations with No Double Booking – Each night of each room or bed is stored as one record with a unique key, so a room or bed can never be booked twice. Holds are released automatically.
Public Website with Online Booking – Each hotel has a public page showing its rooms and services, a booking form for guests and a booking page for each guest.
Online Payments – Stripe, PayPal and Razorpay with webhook support, set up per hotel under Setup, with a test mode so you can try it before taking real payments.
Front Desk & Night Audit – Front desk operations, plus an automatic night audit that closes the day. The business date only moves forward when the audit runs.
Billing That Can't Be Tampered With – Bills are never edited. A wrong line is reversed, and an issued invoice is corrected with a credit note.
Restaurants & Bars with Kitchen/Bar Screens – Menus, price lists and tables for each outlet. Orders send tickets to the kitchen or bar screen.
Laundry Service – Price lists, with laundry orders moving through received, washing, ready and delivered.
Flexible Settlement – Settle service orders and transfers with "Add to the bill" for staying guests, or "Paid by the guest" in card or cash with a receipt. Cash needs an open cash drawer.
Airport & Station Transfers – Set routes with a price per car, the number of passengers per car and the driving time. Staff confirm each booking with a driver and a car.
Guest Pick-Up Requests – Guests can ask for a pick-up on the booking form or on their booking page, at least 12 hours ahead. The hotel gets an email, and staff confirm the request.
Housekeeping & Maintenance – Housekeeping and maintenance work is managed inside the same system as the bookings.
Staff & Payroll Register – Staff hours and a payroll register with your own rules, allowances and deductions.
Reports That Explain Themselves – Each report page explains its own figures at the top.
Guest Emails You Can Edit – Each hotel can change the wording of its emails to guests under Setup.
Role-Based Access – Separate sign-ins for the owner, manager, front desk and service staff.
Security, Backups & System Health – Payment keys and guests' identity numbers are encrypted. Backups are scheduled, and a System health page shows what setup is still missing.

Why This Platform?
 
You get the full, unencrypted Laravel source code. There are no monthly SaaS fees, no per-room charges and no vendor lock-in, and your hotel and guest data stays on your own server.

No double booking: each room-night or bed-night has its own unique record
Bills that can be audited: reversals and credit notes, never silent edits
One system for rooms, restaurants, bars, laundry and transfers
Several hotels under one owner in one installation
A guided command-line setup (php artisan hotel:install) and a System health check
Showcase demo data with two example hotels, photos and two months of activity
Runs on a VPS, a dedicated server, shared hosting or XAMPP (with Apache mod_rewrite)
Includes a PHPUnit test suite

Perfect For
 
Independent hotels, resorts and guest houses
Hotel groups and owners running more than one property
Hostels and properties that sell beds as well as rooms
Hotels with their own restaurant, bar or laundry service
Hotels that offer airport or station pick-ups
Developers and agencies building hotel software for clients
Entrepreneurs starting a hotel management product

Tech Stack
 
PHP 8.3+
Laravel
MariaDB 10.4+ / MySQL 8
Composer
Node.js (to build the styles)
Stripe, PayPal and Razorpay payment integration
PHPUnit

Prerequisites
 
PHP 8.3 or newer with the bcmath, exif, gd (with WebP), intl, mbstring, openssl, pdo_mysql and zip extensions
MariaDB 10.4+ or MySQL 8
Composer, and Node.js to build the styles once
A web server with its document root set to the public folder, with HTTPS (Apache with mod_rewrite can serve the project folder on shared hosting or XAMPP)
Cron, or the Windows Task Scheduler, running every minute (needed for holds, emails, the night audit and backups)
SMTP mail settings for guest emails

Frequently Asked Questions – Hotel Pro
 
What is Hotel Pro?
Hotel Pro is a complete hotel management system built with PHP and Laravel. It lets one owner run one or more hotels and covers reservations, front desk, billing, housekeeping, maintenance, staff and payroll, restaurants, bars, laundry, airport and station transfers, and reports. It also includes a public website with online booking.
 
Can I manage more than one hotel with it?
Yes. One owner can run one or more hotels from a single installation. Each hotel has its own setup, services, guest emails and public website page.
 
What technology is Hotel Pro built with?
It uses PHP 8.3 or newer, Laravel and MariaDB 10.4+ or MySQL 8. Composer installs the packages, and Node.js builds the styles once during setup.
 
Can a room be booked twice by mistake?
No. Each night of each room or bed is stored as one record with a unique key, so the same room or bed can never be booked twice for the same night.
 
Can guests book online?
Yes. Each hotel has a public website page with a booking form, and each guest gets their own booking page. Guests can also ask for an airport or station pick-up from the booking form or from their booking page.
 
Which online payment gateways are supported?
Stripe, PayPal and Razorpay. You enter the keys under Setup > Online payments and add the webhook address shown there to the provider's dashboard. You can try everything in test mode before taking real payments.
 
How does billing work? Can bills be edited?
Bills are never edited. A wrong line is reversed, and an issued invoice is corrected with a credit note. This keeps every bill easy to check.
 
What is the night audit?
The night audit closes the business day, and it runs automatically through the scheduler. The business date only moves forward when the night audit closes the day.
 
Does it support restaurants, bars and laundry?
Yes. Each hotel picks the services it offers and adds menus, price lists and, for restaurants and bars, tables. Restaurant and bar orders send tickets to the kitchen or bar screen. Laundry orders move through received, washing, ready and delivered. Services marked public appear on the hotel's website page with their hours and description.
 
How are service orders and transfers paid for?
There are two ways. "Add to the bill" puts the amount on the staying guest's bill. "Paid by the guest" takes card or cash on the spot and gives a receipt. Cash payments need an open cash drawer.
 
How do airport and station transfers work?
You set up transfer routes with a price per car, the number of passengers one car takes and the driving time. Staff book pick-ups and drop-offs and confirm each one with a driver and a car. Guests can ask for a pick-up at least 12 hours ahead. The hotel gets an email about the request, and staff confirm it.
 
Does it calculate payroll taxes?
No. Payroll is a register where you set your own rules, allowances and deductions. It does not calculate payroll taxes or file anything for any country.
 
Which user roles are available?
There are separate sign-ins for the owner, manager, front desk and service staff, among other roles.
 
Can I run it on shared hosting or XAMPP?
Yes. The recommended setup is a web server with its document root set to the public folder, with HTTPS. Where that can't be set, as on shared hosting or XAMPP, Apache with mod_rewrite can serve the project folder itself. You also need cron, or the Windows Task Scheduler, running every minute.
 
Is demo data included?
Yes. On a test installation, a showcase seeder creates two example hotels with photos and two months of bookings, bills and staff hours. There is also a smaller demo seeder. Neither can run in production.
 
Is the source code encrypted? Are there domain limitations?
No. You get the complete, unencrypted source code with no domain limitations, so you can customise it however you need.
 
How soon will I receive the product after purchase?
You will receive your download link as soon as possible, typically within 1–2 hours of payment verification on working days (Monday–Friday) and within 2–4 hours on weekends (Saturday–Sunday).
 
What support and updates are included? Do you install it?
You get unlimited email support and free updates for one year. Installation is not free. We charge $5 to $10, depending on the software's complexity and criticality.

More details and download link:
https://www.coderobotics.com/product/multi-hotel-management-software
 
What license do I get?
A regular license, which permits use in a single project, for personal or commercial purposes, by you or on behalf of a client. You may not resell the item on its own or as part of a project, and you may not distribute the source files.
