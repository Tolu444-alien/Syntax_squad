# Backend Architecture: Part 1 (Layers, Components & Tech Stack)
**Project:** TrackIt (Campus Lost-and-Found System)
**Author:** Tiamiyu Toluwalope (Member One - Syntax_squad)
**Course:** BU-SEN 209

---

### 1. Architectural Layer and Request Flow
For TrackIt, we will use a standard **3-Tier Layered Architecture** so our code stays organized and easy to debug as our team builds it:

* **Presentation / API Layer (Routes & Controllers):** Handles incoming HTTP requests from the frontend (like a student submitting a lost item form) and returns JSON responses.
* **Business Logic Layer (Services):** Contains the core rules of the app-such as checking if a newly found item matches a lost item report, or verifying ownership security questions before revealing contact details.
* **Data Access Layer (Models / Repository):** Talks directly to our database to save, update, or fetch student records and items reports.

**Step-by-Step Request Flow (Example: Reporting a Found Item):**
1. A student submits a found item with a photo and drop-off location.
2. The **API Layer** validates the input data (making sure required fields like location and description aren't empty).
3. The **Business Logic Layer** saves the image to cloud storage, records the item, and scans existing "Lost" reports for potential keyword/location matches.
4. The **Data Access Layer** writes the new record into the database and returns a confirmation message to the user.

---

### 2. Core Backend Components
Based on the P0 features defined in our PRD, the backend is divided into four main components:

* **Auth & Student Profile Component:** Handles student sign-up, login, and campus verification so only real students can post or claim items.
* **Item Management Component:** Handles creating, searching, filtering (by campus hotspot like Lecture Halls or Hostels), and updating the status of lost and found items.
* **Media Upload Component:** Processes photos uploaded by finders and passes them to external cloud storage so our main server doesn't get slowed down by large image files.
* **Smart Match & Notification Component:** Compares new "Found" posts against active "Lost" reports (by category and campus location) and triggers alerts to notify potential owners.

---

### 3. Technology Stack & Rationale
* **Language & Framework:** **Python / FastAPI**
* **Why we chose it:**
  * **Readable & Clean Syntax:** Python reads almost like plain English, making it faster to write, debug, and collaborate on as a team without getting stuck on complicated boilerplate code.
  * **FastAPI for Modern APIs:** FastAPI is lightweight, fast, and automatically generates interactive API documentation-which makes testing TrackIt's endpoints (like submitting or searching lost items) much easier.
  * **Strong Ecosystem for Future Features:** Since TrackIt will eventually handle image uploads and smart keyword matching between "Lost" and "Found" items, Python has reliable, built-in libraries for text processing and cloud storage integration.
