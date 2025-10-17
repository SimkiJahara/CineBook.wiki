## 2. Overall Description
This section provides a general description of the Cinebook platform. It talks about the intended users and what they need the system to do. This helps to set the stage by explaining who will use the product and what their main goals are.

### 2.1 User Classes and Characteristics
The primary users are the Buyers (customers) and the Theater Owners. They are the ones who will use the system everyday. The Super-Administrator is a critical but separate class of user ( secondary user) . They manage the whole platform from behind the scenes.

#### 2.1.1 User Class: Buyers
Buyers are simply the customers. They are people who want to find and buy movie tickets without any hassle.

**Characteristics:**
- **Finding Movies:** Actively look for movies, use filters like genre or city to narrow things down, and check available showtimes.
- **Making a Choice:** View movie details, like the story, actors, and what other people rated it, so they can decide what to watch.
- **Booking Tickets:** Go through the booking steps, pick their seats from a map, and pay for the tickets using integrated digital wallets.
- **Managing their Account:** Each buyer has their own profile to see their ticket history and update their info.
- **Rating Movies:** After watching a movie, they can give it a rating or write a review. This helps other users.

#### 2.1.2 User Class: Theater Owners
Theater Owners are the business clients on the platform. They are in charge of all the content for their specific cinema halls and branches.

**Characteristics:**
- **Managing Movies and Shows:** Responsible for adding new movies, updating the show schedules, and setting up the seat layouts for their theater's screens.
- **Running their Theater Page:** Use a dashboard to manage their theater profile, check on their different branches and see how things are going.
- **Promotions:** They can create their own promo codes or discounts for their theater to get more people to come.
- **Working Independently:** Each theater owner manages their own section of the site. They can't see or mess with what other theaters are doing.

#### 2.1.3 User Class: Super-Administrator
The Super-Administrator is basically the platform owner . They have full control over the entire Cinebook system and are needed for maintenance and support.

**Characteristics:**
- **System Oversight:** Keep an eye on the activities of all theaters and users to make sure everything is running smoothly.
- **Top-Level Management:** Can manage theater owner accounts, help solve serious problems, and step in when there are critical system issues.
- **Technical Stuff:** Handles backend work, makes sure the database is okay, and ensures the whole system is secure and running well.
- **Final Support:** Is the last point of contact for support requests from Buyers or Theater Owners that can't be solved otherwise.

### 2.2 User Needs
This part lists out what each type of user really needs from the system. These needs are the reason we are building the specific features in Cinebook.

#### 2.2.1 Buyer Needs
- **Easy way to find movies:** Buyers need good search and filter tools (by city, genre, etc) to find what they want quickly.
- **Smooth booking process:** The steps to book a ticket, from picking a show to choosing a seat, have to be simple. The seat map must show real-time availability so a seat isn't sold twice.
- **Simple and safe payment:** They need to be able to pay easily with trusted options like bKash or Nagad.
- **Get a confirmation:** After paying, users must get an instant confirmation, like a digital ticket on their email or SMS.
- **See their booking history:** Users need a profile page where they can check their past and future bookings easily.

#### 2.2.2 Theater Owner Needs
- **Easy-to-use Dashboard:** Theater Owners need one central place to manage everything for their business, from adding a movie to checking sales reports.
- **Full control over content:** The system must let them add, edit, or remove movies, set up showtime schedules, and customize seat maps for their screens.
- **Helpful reports:** To make good decisions, owners need to see clear data about their ticket sales, how full their shows are, and which movies are doing well.
- **Manage their own promotions:** They should have the tools to create their own discounts and promotions without needing to ask the administrator for help.

#### 2.2.3 General and Administrative Needs
- **Good Security:** All users need a safe way to log in. Using OTP for verification is important for keeping accounts secure and building trust.
- **System should be fast:** The platform must be quick and not crash, especially when many people are trying to book seats at the same time.
- **A way to get help:** There should be a simple form or system for both Buyers and Theater Owners to report problems or give feedback.
- **Scalability:** The platform should be built to handle more theaters and users in the future without slowing down


### 2.3 Operating Environment

This part just goes over all the tech stuff, like the hardware, software, and network environment that the Cinebook platform will run on. Basically, making sure it works smoothly for everyone, no matter what device they're using.

---

#### 2.3.1 Hardware

For regular users, the system is designed to run on pretty much any device you've got—your desktop computer, laptop, tablet, or smartphone. No special hardware needed.

On our side, for the servers, we'll need something decent. A cloud server or a dedicated one with at least 4 GB of RAM, a multi-core processor (like an Intel Core i5 or something just as good), and at least 50 GB of fast SSD storage. This is to handle the database and all the media files, you know, like movie posters and stuff.

---

#### 2.3.2 Operating Systems

Since the whole thing is a website, it's cross-platform. You can get to it from any modern operating system. So if you have Windows 10 or 11, a newer macOS, some version of Linux, or a recent-ish iPhone or Android, you're good to go.

The backend is built with Python, so for the server, we'll need a server OS. We'd prefer to use Linux (like Ubuntu Server), but Windows Server would work too.

---

#### 2.3.3 Software and Apps

* **The Website (Frontend):** It’s built with the usual stuff—HTML5, CSS3, and JavaScript. We might use something like React.js for the interactive parts, like the seat selection map. It'll work on all the big web browsers: Chrome, Firefox, Edge, and Safari, as long as they're not super old versions.
* **The Brains (Backend):** This runs on Python 3.8+ with the FastAPI framework. We'll use WebSockets for real-time stuff, like when you're picking a seat, it updates for everyone instantly. It'll also be hooked up to send emails and texts for your confirmations.
* **Other Tools:** We'll need a library that can generate QR codes for the e-tickets.

---

#### 2.3.4 Database

We're using a standard relational database, probably PostgreSQL or MySQL. This is where all the user info, movie lists, and bookings get stored. It's set up to handle different theater branches if needed. To talk to the database, we're using SQLAlchemy in Python, which just makes everything run more efficiently.

---

#### 2.3.5 Playing Nice with Others

The platform has to connect to a few third-party services to work right.
* **Payment:** It'll integrate with the bKash and Nagad APIs to handle payments securely.
* **Notifications:** It'll connect to an email or SMS service to send you booking confirmations.
* It uses all the standard web protocols (HTTP/HTTPS, WebSockets) and can even pull in movie data from other APIs if we need to.

---

#### 2.3.6 Network Needs

You'll need a stable internet connection, obviously. We'd say at least 5 Mbps so pages don't take forever to load. For real-time features like picking a seat, a fast connection with low lag is better to avoid two people booking the same seat. All communication is secured using HTTPS. The server itself needs a rock-solid connection, with the firewall configured to let traffic through on the right ports.

---

#### 2.3.7 Security Stuff

Security's a big deal. All the data going between your browser and our server is encrypted. When you log in with a one-time password, everything is securely hashed so it's not readable. We're following all the best practices to stop common attacks like SQL injection and XSS, mostly by using FastAPI's built-in security tools and keeping all our software up-to-date.

