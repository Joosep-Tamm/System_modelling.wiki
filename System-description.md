Scooter Sharing System Description

Our system models a **scooter** sharing platform, similar to services like Bolt. The platform allows **riders** to locate, unlock, and ride scooters using a mobile application. After completing a **trip**, the user must park the scooter in a designated **parking zone** and take a picture to confirm proper placement. The system also supports **maintenance staff** who redistribute scooters and perform necessary repairs, as well as **administrators** who oversee operations.

The main element of the system is the **scooter**. Each scooter has attributes such as a unique ID, battery level, current location, and status (e.g., available, in-use, charging, or out-of-service). The scooter's current status is managed by the **Scooter Status** class, ensuring clear tracking of availability and condition.

All individuals that interact with the system (riders, administrators, and maintenance staff) AKA **users** access it through personal accounts that include their name, email, and phone number. A **rider** can optionally buy and link a physical **key card** to their account for unlocking scooters without using the mobile app. Riders can take many **trips** over time, while each trip belongs to exactly one rider and involves exactly one scooter. A trip includes information such as start location, end location, duration, and cost.

When a trip ends, the system generates a payment **transaction** and a 1:1 associated **invoice**. A user can have many payment transactions over time.

Scooters must be parked in designated **parking zones**. Each parking zone can contain multiple scooters, but a scooter can only be in one zone at a time, if it is in a zone at all. **Maintenance staff** are responsible for moving scooters between parking zones, charging their batteries, and repairing damaged scooters.

The system integrates with Google Maps to display scooter locations and plan routes for users. This is modeled as an external system that provides location and navigation data.

Overall, this model captures the essential elements of a scooter sharing service and the relationships between them. It supports multiple user roles, including customers, maintenance staff, and administrators.