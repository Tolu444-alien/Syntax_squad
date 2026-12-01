# CAMPUS LOST AND FOUND SYSTEM

## Architectural Decisions

### 1. Shape-of-System Decision

For our Campus Lost and Found System, we have decided to use a **Modular Monolithic Architecture**.

This means that the application will be developed as one backend system, but its functions will be divided into separate modules.

The modules will include:

- **User Management:** Handles student registration, login and authentication.
- **Lost Items:** Handles reports of missing belongings.
- **Found Items:** Handles reports of items found on campus.
- **Claims Management:** Handles requests from students claiming lost belongings.
- **Admin Management:** Allows administrators to manage reports and verify claims.

We chose this architecture because it is simple to develop, easy to maintain and suitable for a student project. It also allows us to organize different parts of the application without creating multiple independent servers.

### 2. Database Decision and Hosting

We have decided to use **PostgreSQL** as our database.

PostgreSQL is a relational database management system that stores information in organized tables.

It will be used to store:

- Student information and account details.
- Lost and found item records.
- Item descriptions and locations.
- Claims and verification records.
- Item status and report dates.

For database hosting, we plan to use **Supabase**, which provides managed PostgreSQL database hosting.

Our Node.js backend will be hosted on **Render**.

We chose these services because they provide convenient hosting options and reduce the need to manage our own physical servers.

### 3. What to Buy and What to Build

For this project, we plan to use existing tools and services for common technical functions while developing the main application features ourselves.

**Existing Tools and Services We Plan to Use:**

- Node.js: Backend runtime environment.
- Express.js: Backend framework for creating APIs.
- PostgreSQL: Database management system.
- Supabase: Database hosting.
- Render: Backend application hosting.
- bcrypt: Password hashing for user security.
- Cloudinary: Image storage for uploaded item pictures.

**Features We Plan to Build Ourselves:**

- Student registration and login system.
- Lost item reporting.
- Found item reporting.
- Searching and filtering reported items.
- Claim submission and verification.
- Administrator dashboard for managing reports.

We chose this approach because using existing tools for common services saves development time and allows us to concentrate on building the main features of the Campus Lost and Found System.

### Conclusion

The selected architecture, database and hosting services will provide a simple and organized foundation for developing our Campus Lost and Found System. These decisions are suitable for our project because they support easy development, maintenance, data management and future improvements.