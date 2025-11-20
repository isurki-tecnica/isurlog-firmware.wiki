# 7. IsurDASH Platform

IsurDASH is the centralized web platform from which the entire fleet of **ISURLOG** dataloggers is managed. It is designed to offer an intuitive and powerful interface that allows users to not only view collected data but also configure and control the devices remotely.

All data sent by the **ISURLOG** is received on Isurki's secure servers, where it is stored indefinitely, guaranteeing that the history of measurements is never lost.

For advanced users, **API access** is offered, allowing the integration of **ISURLOG** data into third-party applications or SCADA systems. Furthermore, for organizations requiring total control over their data, the IsurDASH platform can be installed on the client's own servers. For both API access and custom installation options, contact Isurki.

## 7.1. First Steps: Access and Login

Access to the IsurDASH platform is done through a standard web browser. The sign-up process is initiated via an email invitation to guarantee account security.

### Account Creation Process

1.  **Account Creation:** To gain access, the user must first provide a valid email address to the Isurki team. An email containing an invitation link to the platform will be sent to this address.
2.  **Establish Password:** The user must click the link received in the invitation email. They will be redirected to a secure IsurDASH page where they can establish their personal password.
3.  **Login:** Once the password is set, the user can access the platform at any time from the following address:

    * **Login URL:** `https://isurdash.isurki.com/login`
    
    To log in, the user must use their email address and the password created in the previous step.

> **Note:** If the user forgets their password, they can use the "**Forgot password?**" option on the same login screen to recover it. For any other access issues, contact the Isurki support team.

## 7.2. Main Control Panel (Dashboard)

The Dashboard is the main screen to which the user is directed after logging in. Its objective is to provide a quick, overall view of the complete status of the **ISURLOG** device fleet.

The page is organized into several key sections:

### Fleet Summary

In the upper part, numerical indicators are shown, offering an instant summary of the fleet's status:

* **Total Isurlogs:** The total number of dataloggers registered in the account.
* **Online:** How many devices have recently transmitted data.
* **Offline:** How many devices have exceeded the expected time without transmitting.
* **Alarms Generated:** The total number of alarm events recorded by the devices.

<img width="1000" alt="IsurDASH Dashboard Fleet Summary Screenshot" src="https://github.com/user-attachments/assets/de57b912-df16-4b42-896c-1bc63993e455" />

### Daily Activity Chart and Device Map

The Daily Activity Chart is a bar graph that visualizes the historical activity of the fleet day by day. For each day, two values are represented:

* The number of **ISURLOGs** that have been online.
* The total number of transmissions performed by all those devices together.

The Device Map includes an interactive map showing the geographical location of each **ISURLOG**, allowing for quick visual localization of the equipment deployed in the field.

<img width="1000" alt="IsurDASH Dashboard Activity Chart and Map Screenshot" src="https://github.com/user-attachments/assets/5c629d51-c78b-4251-999e-c46bca5b77dd" />


