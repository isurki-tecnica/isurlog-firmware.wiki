# 7. IsurDASH Platform

IsurDASH is the centralized web platform from which the entire fleet of **ISURLOG** dataloggers is managed. It is designed to offer an intuitive and powerful interface that allows users to not only view collected data but also configure and control the devices remotely.

All data sent by the **ISURLOG** is received on Isurki's secure servers, where it is stored indefinitely, guaranteeing that the history of measurements is never lost.

For advanced users, **API access** is offered, allowing the integration of **ISURLOG** data into third-party applications or SCADA systems. Furthermore, for organizations requiring total control over their data, the IsurDASH platform can be installed on the client's own servers. For both API access and custom installation options, contact Isurki.

## Top Toolbar

A toolbar is present at the top of **every** page in IsurDASH — not just the Dashboard:

<img width="1000" alt="IsurDASH top toolbar" src="images/7-top-toolbar.png" />

* **Filtros de tiempo:** restrict the data shown to a time window — quick presets (e.g. last 1 hour, last 2 hours) or a custom date range.
* **Filtros de Tags:** restrict the data shown to devices carrying specific [Tags](7.7-Tags).
* **Light/dark mode switch:** toggles the theme; saved per user.
* **Notification bell:** all notifications (alarms, low battery, etc.) across the fleet.
* **User button:** shows your username; opens a menu to edit your profile, configure notifications, manage access keys, and log out. *(Covered in detail in section 7.9, coming soon.)*

The two filters apply **globally**: once set, they affect what you see across [7.2. Dashboard](7.2-Main-Control-Panel-Dashboard) (the map only shows Isurlogs matching the selected tags, alarm counts adjust to the selected time window), [7.3. Devices](7.3-Devices) (Isurlogs list), [7.4. Alarms](7.4-Alarms), and Registro de eventos — every page reflects the same active filters until you change them.

## Contents

* **[7.1. First Steps: Access and Login](7.1-First-Steps-Access-and-Login)** — creating your account and logging in.
* **[7.2. Main Control Panel (Dashboard)](7.2-Main-Control-Panel-Dashboard)** — the fleet map, alarms panel, and summary charts.
* **[7.3. Devices](7.3-Devices)** — the Isurlogs list, adding a device, per-device visualization and configuration, and local Bluetooth connection.
* **[7.4. Alarms](7.4-Alarms)** — fleet-wide alarm analytics and the full alarm history.
* **[7.5. Users](7.5-Users)** — user roles, creating users, and assigning devices.
* **[7.6. Profiles](7.6-Profiles)** — configuration templates you can apply to multiple devices at once.
* **[7.7. Tags](7.7-Tags)** — organizing and filtering the fleet with custom labels.
* **[7.8. Device Maintenance](7.8-Device-Maintenance)** — firmware updates, remote REPL, factory reset, and other maintenance actions.
* **7.9. Account Settings** 🚧 — editing your profile, notification preferences, and access keys from the user menu. *(Coming soon.)*
