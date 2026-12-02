# Obydullah Job Application Tracker

[![Download from WordPress.org](https://img.shields.io/badge/Download-WordPress.org-%230645ad?logo=wordpress&logoColor=white)](https://wordpress.org/plugins/obydullah-job-application-tracker/)

📌 **Download the latest stable release:** https://wordpress.org/plugins/obydullah-job-application-tracker/

![PHP](https://img.shields.io/badge/PHP-8.5-777BB4?logo=php&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-7.2-21759B?logo=wordpress&logoColor=white)
![License](https://img.shields.io/badge/License-GPLv2-orange)
![Version](https://img.shields.io/badge/Version-1.0.1-informational)

## Description

**Obydullah Job Application Tracker** is a lightweight yet powerful WordPress plugin that turns your admin dashboard into a personal job-search command center. Log every application you send, follow up on interviews, track offers and rejections, and filter your pipeline in real time — all without leaving WordPress.

Built with native WordPress APIs (custom table, admin menus, AJAX), no third-party dependencies, and a modern Tailwind-inspired UI.

## Features

- **Dashboard with live stats** — total applications, interviews, offers, and rejections at a glance.
- **Full application tracker** — company, role, location, job URL, status, priority, dates, salary, contact info, and notes.
- **Real-time filtering** — search by company/role/location and filter by status and priority with a dedicated Filter button.
- **AJAX pagination** — browse your pipeline without full page reloads.
- **Quick actions** — view details in a modal, edit inline, and delete with confirmation.
- **Status pipeline** — Saved, Applied, Interview, Offer, Rejected, Withdrawn.
- **Priority flags** — High / Medium / Low.
- **Full-width responsive layout** — works great on any screen size.
- **Secure by default** — nonce-verified AJAX, capability checks, prepared SQL statements, and sanitized inputs.

## Screenshots

### 1. Dashboard

![Dashboard](screenshots/Dashboard.png)

The command center: KPI stat cards, a searchable/filterable table, inline actions, and AJAX pagination.

### 2. Add / Edit Application

![Add Application](screenshots/Add_Application.png)

A clean two-column form for logging a new application or editing an existing one.

### 3. Application Details

![View Application](screenshots/View_Application.png)

The modal detail view showing the full record for any application.

## Requirements

- WordPress 7.0 or higher
- PHP 8.0 or higher
- MySQL 8.0 (or MariaDB compatible)

## Installation

1. Upload the `obydullah-job-application-tracker` folder to `/wp-content/plugins/`, or install via **Plugins → Add New**.
2. Activate the plugin through the **Plugins** screen.
3. A **Job Tracker** menu item appears in the admin sidebar — start adding applications.

The plugin creates its own table (`wp_ojat_applications`) on activation; no configuration required.

The easiest way is to install it directly from the WordPress plugin directory: [Obydullah Job Application Tracker on WordPress.org](https://wordpress.org/plugins/obydullah-job-application-tracker/) → **Download** → install the ZIP via **Plugins → Add New → Upload Plugin**.

## Frequently Asked Questions

**Do I need a developer to set this up?**
No. It's a standard plugin — activate and go.

**Is my data safe?**
Yes. All AJAX requests are nonce-verified, all inputs are sanitized, and every query uses prepared statements.

## Changelog

### 1.0.0

- Initial release.

## Credits

- **Author:** Shaik Obydullah
- **Author URI:** [https://obydullah.com](https://obydullah.com)
- **Plugin URI:** [Obydullah Job Tracker Project](https://obydullah.com/project/obydullah-job-application-tracker-wordpress-plugin/)
- **WordPress.org:** [https://wordpress.org/plugins/obydullah-job-application-tracker/](https://wordpress.org/plugins/obydullah-job-application-tracker/)

## License

GPL v2 or later — see [LICENSE](https://www.gnu.org/licenses/gpl-2.0.html).
