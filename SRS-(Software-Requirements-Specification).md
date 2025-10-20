# Cinebook - A Unified Cinema Ticket Booking Platform

* Created by: [SM] [NF] [NS] [TN]  
*October 2025*
---
## 1.Introduction

### 1.1 Purpose

The purpose of this software is to revolutionize the way movie-goers and theater chains interact by providing a unified, online platform for movie ticket booking.

Traditionally, customers have had to physically visit booking booths and wait in long queues, or use company-specific online portals that limit their choices to a single chain and sometimes not getting seats at the hall at all.

Our platform aims to eliminate these barriers by offering a comprehensive solution that connects multiple theater chains with movie-goers in a single, accessible environment.

Unlike existing B2C platforms such as Star Cineplex’s seat booking website, this system is designed as a B2B2C model, enabling various theater chains to register and manage their offerings.

This approach will allow users to view and book seats across all participating cinemas in their city, providing a holistic overview of movie availability and seat options.

The platform will streamline the ticket purchasing process, enhance user convenience, and support theater chains in reaching a broader audience without the need to develop their own booking systems.

---

### 1.2 Intended Audience

This document is intended for a diverse group of stakeholders involved in the development, deployment, and promotion of the Cinema Movie Ticket Registration System:

- **Developers**: Responsible for designing, implementing, and maintaining the system according to specified requirements and constraints.
- **Testers**: Tasked with validating system behavior, creating test scenarios, and ensuring that all functional and non-functional requirements are met.
- **Quality Analysts**: Charged with developing comprehensive test strategies, analyzing project quality, and assessing system performance to ensure compliance with industry standards.
- **Product Managers**: Oversee the development process, ensuring alignment with project requirements, and planning optimal team solutions within defined constraints.
- **Marketing Staff**: Use the SRS to understand the project’s objectives and strategize effective product promotion to maximize user adoption and engagement.

---

### 1.3 Intended Use

Serves as a foundational reference for all phases of development, ensuring everyone works toward the same goals.

- Guides developers in designing solutions that meet both functional and non-functional requirements, helping deliver a product that matches user expectations.
- Enables testers and quality analysts to create and execute test plans that validate system performance, reliability, and usability.
- Helps product managers plan project activities, allocate resources, and ensure development aligns with requirements.
- Provides marketing staff with insights into the system’s objectives, supporting effective promotional strategies.
- Facilitates clear communication among all stakeholders, ensuring a shared understanding of project goals and deliverables.

---

### 1.4 Product Scope

The Cinema Movie Ticket Registration System aims to:

- Establish a B2B2C business model that accommodates both theater chain companies and movie-goers on a single platform.
- Enable users to browse movie premieres and showtimes across all registered chains and their branches, providing greater choice and flexibility compared to traditional, company-specific booking systems.
- Offer theater companies access to a wider user base and the benefits of online seat selling, reducing the need for each chain to develop and maintain its own booking infrastructure.
- Support features such as seat selection, secure payment processing, booking confirmation, and user reviews, all within an intuitive and user-friendly interface.
- Enhance operational efficiency for theaters and improve the overall movie-going experience for customers.

---

### 1.5 Risk Definitions

Several risks must be considered to ensure the system’s reliability and integrity:

- **Security vulnerabilities**: Potential threats arising from the use of third-party payment gateways, which could expose sensitive user data or financial information.
- **Server overload**: The risk of system failure or degraded performance during periods of high demand, such as the release of highly anticipated movies.
- **User abuse**: The possibility of users manipulating the theater rating system, leading to inaccurate or misleading reviews.
- **Administrative abuse**: The risk that theater companies may misuse administrative privileges, such as unlawfully banning users who post negative reviews under the guise of enforcing a code of conduct.
- **Regulatory compliance**: Ensuring the system adheres to relevant data protection, payment processing, and consumer rights regulations to avoid legal and reputational issues. For example: Keeping the email and contact information of the customer safe, keeping an option to delete data for customers respecting their right to privacy.


## 2. Overall Description
This section provides a general description of the Cinebook platform. It talks about the intended users and what they need the system to do. This helps to set the stage by explaining who will use the product and what their main goals are.

---

### 2.1 User Classes and Characteristics
The primary users are the Buyers (customers) and the Theater Owners. They are the ones who will use the system everyday. The Super-Administrator is a critical but separate class of user ( secondary user) . They manage the whole platform from behind the scenes.

---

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

---

### 2.2 User Needs
This part lists out what each type of user really needs from the system. These needs are the reason we are building the specific features in Cinebook.

---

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

---

### 2.3 Operating Environment

This part just goes over all the tech stuff, like the hardware, software, and network environment that the Cinebook platform will run on. Basically, making sure it works smoothly for everyone, no matter what device they're using.

---

#### 2.3.1 Hardware

For regular users, the system is designed to run on pretty much any device you've got-your desktop computer, laptop, tablet, or smartphone. No special hardware needed.

On our side, for the servers, we'll need something decent. A cloud server or a dedicated one with at least 4 GB of RAM, a multi-core processor (like an Intel Core i5 or something just as good), and at least 50 GB of fast SSD storage. This is to handle the database and all the media files, you know, like movie posters and stuff.


#### 2.3.2 Operating Systems

Since the whole thing is a website, it's cross-platform. You can get to it from any modern operating system. So if you have Windows 10 or 11, a newer macOS, some version of Linux, or a recent-ish iPhone or Android, you're good to go.

The backend is built with Python, so for the server, we'll need a server OS. We'd prefer to use Linux (like Ubuntu Server), but Windows Server would work too.


#### 2.3.3 Software and Apps

* **The Website (Frontend):** It’s built with the usual stuff—HTML5, CSS3, and JavaScript. We might use something like React.js for the interactive parts, like the seat selection map. It'll work on all the big web browsers: Chrome, Firefox, Edge, and Safari, as long as they're not super old versions.
* **The Brains (Backend):** This runs on Python 3.8+ with the FastAPI framework. We'll use WebSockets for real-time stuff, like when you're picking a seat, it updates for everyone instantly. It'll also be hooked up to send emails and texts for your confirmations.
* **Other Tools:** We'll need a library that can generate QR codes for the e-tickets.


#### 2.3.4 Database

We're using a standard relational database, probably PostgreSQL or MySQL. This is where all the user info, movie lists, and bookings get stored. It's set up to handle different theater branches if needed. To talk to the database, we're using SQLAlchemy in Python, which just makes everything run more efficiently.


#### 2.3.5 Playing Nice with Others

The platform has to connect to a few third-party services to work right.
* **Payment:** It'll integrate with the bKash and Nagad APIs to handle payments securely.
* **Notifications:** It'll connect to an email or SMS service to send you booking confirmations.
* It uses all the standard web protocols (HTTP/HTTPS, WebSockets) and can even pull in movie data from other APIs if we need to.


#### 2.3.6 Network Needs

You'll need a stable internet connection, obviously. We'd say at least 5 Mbps so pages don't take forever to load. For real-time features like picking a seat, a fast connection with low lag is better to avoid two people booking the same seat. All communication is secured using HTTPS. The server itself needs a rock-solid connection, with the firewall configured to let traffic through on the right ports.


#### 2.3.7 Security Stuff

Security's a big deal. All the data going between your browser and our server is encrypted. When you log in with a one-time password, everything is securely hashed so it's not readable. We're following all the best practices to stop common attacks like SQL injection and XSS, mostly by using FastAPI's built-in security tools and keeping all our software up-to-date.

---

### 2.4 Constraints

---
#### 2.4.1 Technical Constraints
* Use of  standard web technologies so that the movie ticket web app is  compatible with major web browsers
* Selection of appropriate payment API’s for secure payment
* Consideration of system scalability to handle an increasing number of Users and concurrent bookings
* Real time seat availability and booking synchronization  requires efficient backend and database design

#### 2.4.2 Time Constraints
* Implementation of Specific features within a limited time maybe two weeks
* A MVP  before the semester ends

#### 2.4.3 Budget Constraints
* Limited financial resource available for hosting,domain registration and API subscription
* No budget Allocation for professional marketing

#### 2.4.4 Regulatory and Compliance Constraints
* Compliance with data protection and privacy laws for storing user information and payment details.
* Respect for copyright and licensing laws when using movie posters, images, or third-party content.

#### 2.4.5 Resource Constraints
* No professional developers with specific technical expertise
* Use of open source software tools due to licensing and cost limitations


---
### 2.5 Assumptions

The software requirements specification in expectation that The theater Owners and customers actively use the platform. The theater owners should provide updated and accurate information like movie schedules,seat availability and pricing data.The theater owners should also provide a reliable payment gateway which is available most of the time and validates payment quickly.Also the customers actively use the platform to book tickets.

---
#### 2.5.1 User participation
Assumes that customers will actively use this platform by searching for movies, book tickets for desired shows and complete payment promptly

#### 2.5.2 User proficiency
Assumes that customers possess a basic understanding of online platforms and can navigate, register, log in, and complete transactions without difficulty.

#### 2.5.3 Administrator Authority
Assumes that administrators(theater owners) have the necessary technical skills and authority to manage movie listings, theater schedules, seat allocations, and user accounts effectively.

#### 2.5.4 Document Accessibility
Assumes that all intended users have access to the SRS and can comprehend its content properly and effectively, fostering a unified understanding of the project objectives and requirements

#### 2.5.5 Document Relevance
Assumes that the information presented in this SRS accurately reflects the specific functional and non-functional requirements of the Movie Ticket Booking Web Application and aligns with stakeholder needs.

#### 2.5.6 Aligned objectives
Assumes that the goals and expectations described in the SRS are fully aligned with the objectives of developers, testers, project managers, stakeholders, and end users to ensure smooth development and implementation.

#### 2.5.7 Stakeholder Collaboration
Assumes effective coordination among developers, designers, and stakeholders to ensure that the system’s requirements and objectives remain aligned throughout development.

#### 2.5.8 Consistent Connectivity
Assumes that customers and theater owners  have consistent and reliable internet connectivity to ensure real-time updates of seat availability and successful transaction processing.

## 3. Requirements

### 3.1 Functional Requirements
Functional requirements describe the core functionalities of the cinema booking system, focusing on user interactions, data handling, and system behaviors.

#### 3.1.1 User Registration and Authentication

**User Story**: As a potential user (buyer or theater owner), I want to register for an account so that I can access the system's features securely.  
**Acceptance Criteria**:  
- The system shall provide separate registration forms for buyers (role: user) and theater owners (role: theater).  
- Required fields include email or phone number, password, full name, and role selection.  
- Upon submission, the system sends an OTP (One-Time Password) via email for verification.  
- Successful registration creates a user profile in the database and redirects to the login page.  
- Error handling: Display clear messages for invalid inputs (weak password, duplicate email).  
- The system prevents registration if the email/phone is already in use.  

**User Story**: As a registered user (buyer or theater owner), I want to log in to my account so that I can access personalized features like bookings or dashboard.  
**Acceptance Criteria**:  
- The system shall provide a login form accepting email/phone and password.  
- Upon submission, the system authenticates credentials against the database.  
- Successful login generates a session token and redirects based on role: buyers to the movie listings page, theater owners to their dashboard.  
- Failed login (wrong credentials) displays an error message.  
- Include a "Forgot Password" option that sends a reset link to the registered email.  
- Logout functionality clears the session and redirects to the home page.  

**User Story**: As a registered user, I want to recover my password so that I can regain access if forgotten.  
**Acceptance Criteria**:  
- User enters registered email on the forgot password form.  
- System sends a link via email.  
- Successful reset logs the user in and updates the password in the database.  

#### 3.1.2 User Profile and Booking History

**User Story**: As a buyer, I want to view and edit my profile so that I can keep my information up-to-date for bookings and communications.  
**Acceptance Criteria**:  
- Upon login, buyers access a "My Profile" section displaying current details (name, email/phone, address, payment methods).  
- Editable fields include name, address, phone, and adding/removing saved payment methods (bKash/Nagad accounts).  
- Changes require confirmation.  
- Profile photo upload is supported.  
- System saves updates to the database and shows a success message.  
- Validation: Ensure email/phone format is correct; prevent saving without required fields.  

**User Story**: As a buyer, I want to view my booking history so that I can track past and upcoming movie tickets.  
**Acceptance Criteria**:  
- In the "My Bookings" section, display a list of all bookings with details: movie title, showtime, branch, seats, date, QR code, and status (confirmed, used, cancelled).  
- Filter options: by date range, movie, or status.  
- For upcoming bookings, show reschedule/cancel options (if within policy, e.g., 24 hours before showtime).  
- No data for non-logged-in users; redirect to login if accessed.  

**User Story**: As a theater owner, I want a dashboard to view my theater profile, branches so that I can manage my operations effectively.  
**Acceptance Criteria**:  
- Upon login, theater owners access a role-specific dashboard showing theater profile (name, contact info), list of branches.  
- Editable theater profile: Update name, description, contact details, and add/remove branches (each branch includes address, seat layout).  
- Real-time updates via WebSockets for live booking counts.  
- Access restricted to theater owner role; super-admin can view all dashboards.  

#### 3.1.3 Customer Support and Feedback System

**User Story**: As a user, I want to provide feedback or ratings on the system so that I can help improve the service.  
**Acceptance Criteria**:  
- Post-booking or on a dedicated "Feedback" page, users submit ratings (1-5 stars) and comments on aspects like app usability, booking process, or theater experience.  
- For system-wide feedback, include a form with optional fields for email (for follow-up).  
- Aggregate feedback: Display average ratings publicly (anonymized) and store in database for admin review.  
- Prevent spam: Limit submissions to one per user per week; require login for post-booking feedback.  
- Thank-you message after submission.  

**User Story**: As a theater owner or super-admin, I want to view and respond to feedback so that I can resolve user issues efficiently.  
**Acceptance Criteria**:  
- In the dashboard, list all feedback entries, filterable by user, category, or date.  
- View full details, including attachments; add notes or responses if needed.  
- For theater owners, view only tickets related to their branches; super-admin sees all.

#### 3.1.4: Movie Details and Showtime Selection

**User Story:** As a Movie Patron, I want to view detailed information about a movie and see a list of available showtimes so that I can choose the best time and location for my viewing experience.

* **Display Movie Details**: The system must display the movie's title, synopsis, runtime, genre, cast, and high-resolution poster/image upon selection.
* **Display Showtime List**: The system must list all available showtimes for the selected movie, filtered by date and cinema location (if applicable).
* **Select a Showtime**: The user must be able to select an available showtime, which will then proceed to the seat selection interface.
* **Show Price Information**: The system must clearly display the ticket price associated with the selected showtime before the user proceeds to seat selection

---

#### 3.1.5 Seat Selection Interface

**User Story:** As a Movie Patron, I want to view an interactive seating map and easily select/deselect my seats so that I can reserve my preferred spots in the cinema hall and see the updated total cost.

* **Display Seating Map**: The system must display an interactive, visual map of the cinema hall for the selected showtime.
* **Indicate Seat Status**: The map must visually differentiate between available seats (selectable), reserved/sold seats (unselectable), and currently selected seats (by the user).
* **Select and Deselect Seats**: The user must be able to select and deselect seats by clicking or tapping them. Selected seats must be added to a temporary reservation list.
* **Display Total Cost**: The system must dynamically update and display the total cost based on the number of selected seats.
* **Proceed to Checkout**: A button must be available to proceed from the seat selection interface to the payment or confirmation page.

---

#### 3.1.6 Movie Reviews and Ratings

**User Story:** As a Movie Patron, I want to submit a rating and a written review for a movie so that I can share my opinion with the community and help others make informed viewing decisions.

* **View All Reviews**: The system must display all submitted reviews and ratings for a specific movie, ordered by recency.
* **Display Average Rating**: The system must calculate and display the current average star rating for the movie (e.g., 4.2/5 stars).
* **Submit a Rating**: Authenticated users must be able to submit a rating between 1 and 5 stars for a movie.
* **Submit a Text Review**: Authenticated users must be able to submit a text-based review (limited to 500 characters) along with their rating.
* **Prevent Duplicate Review**: The system must prevent a single user from submitting more than one review per movie.

#### 3.1.7 VIEW MOVIE LISTINGS PAGE

**USER STORY: As a theatre-goer, I want to see a movie listings page, so that I know which movies are available for watching across all theatres.** 

1. **Child Story: As a theatre-goer, I want to see listings of all movies available today across all theaters, so that I know what is immediately watchable.**

    Acceptance Criteria (BDD Scenarios):
    - *Scenario: Movies are no longer available for today*  

        Given there are no movies scheduled for today at a time-slot later than when I am browsing the listing,  
When I visit the “Showing today!” page,  
Then I should see a hyperlink saying “No more movies available for today. Check weekly movies instead” that directs me to the weekly movie listings page instead.

    - *Scenario: Movies are available today*  

        Given there are movies scheduled for today at a time-slot later than when I am browsing the listing,  
When I visit the “Showing today!” page,  
Then I should see a list of movies, with their title, genres, poster, and list of theatre branches where they are available for today.  


    - *Scenario: User clicks on a theatre branch on a movie card*  

        Given there is a movie card in the movie listings page that shows the list of branches where that movie is available today,  
When I click a branch from the list,  
Then I am directed to the screening listings page where the filters for the movie name, branch name and today’s date are automatically applied.  

        More on the screening listings page and its filtering system later on in the document.

2. **Child Story: As a theatre-goer, I want to see listings of all movies available this week across all theatres, so that I can plan for the week.**

    Acceptance Criteria (BDD Scenarios):
    - *Scenario: Movies are no longer available for this week*  

        Given there are no movies scheduled for this week on a day later than when I am browsing the listing,  
When I visit the “Showing this week!” page,  
Then I should see a message saying “No movies available for this week. Please wait for next week’s schedule to be published.”

    - *Scenario: Movies are available this week*  

        Given there are movies scheduled for this week on a day later than when I am browsing the listing,  
When I visit the “Showing this week!” page,  
Then I should see a list of movies, with their title, genres, poster, and list of theatre branches where they are available for any day of the week.  

    - *Scenario: User clicks on a theatre branch on a movie card*  

        Given there is a movie card in the movie listings page that shows the list of branches where that movie is available for the week,  
When I click a branch from the list,  
Then I am directed to the screening listings page where the filters of the movie name and branch name are automatically applied. 

        More on the screening listings page and its filtering system later on in the document.
  
3. **Child Story: As a theatre-goer, I want to see listings of movies that are coming soon, i.e., not yet premiered anywhere, so that I do not miss any new releases.**

    Acceptance Criteria (BDD Scenarios):
    - *Scenario: No new movies that are coming soon*  

        Given there are no movies scheduled to premiere soon,  
When I visit the “Coming Soon!” page,  
Then I should see a hyperlink saying “We do not have any upcoming releases. Browse already available shows instead” that can direct me to the weekly movie listings page instead.

    - *Scenario: Releases are coming soon*  

        Given there are movies scheduled to premiere soon,  
When I visit the “Coming Soon!” page,  
Then I should see a list of movies, with their title, genres, poster, and a list of theatre branches where they will be available in the future.  

    - *Scenario: User clicks on a theatre branch on a movie card*  

        Given there is a movie card in the movie listings page that shows the list of branches where the movie will be premiering soon,  
When I click a branch from the list,  
Then I am shown a tentative date of the premiere.

#### 3.1.8 VIEW SCREENING LISTINGS PAGE

**USER STORY: As a theatre-goer, I want to see a screening listings page, so that I can know the theatre chain, branch, day of the week, time-slot, hall number, and ticket price of each screening.**

Given there are movie screenings available for the week,  
When I visit the screening listings page,  
Then I should see a list of all screenings for all movies across all theatres for the week.  
Each screening in the screening list should have the movie title, the theatre company name, the branch of the theater, the hall of the branch, the day on which it is showing, the time-slot of the day, and lastly the ticket prices for different seats of that hall.

All available screenings will be shown in the listing, unless a filter is applied. More on filtering the screening list later.

A screening listing differs from a movie listing in the way that a movie card will only display the details of the movie itself (title, genre, duration, and list of theatre branches that have obtained the right to screen that movie).  
On the other hand, a screening card will have the full detailed description of the screening:
- Movie to be screened.
- Where specifically it will be screened, that is, the company, branch and hall of the theater where the screening will take place.
- When specifically it will be screened, i.e., the day and time of the screening.
- How much the screening costs to watch, i.e., different ticket prices for different seat types of that specific hall.

#### 3.1.9 FILTER SCREENING LISTINGS PAGE

**USER STORY: As a theatre-goer, I want to see a movie listings page, so that I know which movies are available for watching across all theatres.** 

1. **Child Story: As a theatre-goer, I want to filter screenings by movie title, so that I can see all the available screenings of that movie across all theatre halls on all days of the week.**

    Acceptance Criteria (BDD Scenarios):  
Given I am on the screening listings page  
And there are screenings available for the week  
And there is a searchable list of movies that are available to book on the platform in the filters section  
And I can pick one or more movies from that movie list for filtering  
When I pick the movie names that I want to filter  
And click the Apply Filter button  
Then I will be shown all the screenings for that specific movie across all halls of all branches of all theatre companies during the entire week.

2. **Child Story: As a theatre-goer, I want to filter screenings by theatre company name, so that I can see what is available across all the branches of that specific company for the week.**

    Acceptance Criteria (BDD Scenarios):  
Given I am on the screening listings page  
And there are screenings available for the week  
And there is a list of theatre companies that are registered on the platform in the filters section  
And I can pick one or more companies from that company list for filtering  
When I pick the company names that I want to filter  
And click the Apply Filter button  
Then I will be shown all the screenings for all movies available across all halls of all branches of that specific theatre company during the entire week.
  
3. **Child Story: As a theatre-goer, I want to filter screenings by theatre branch, so that I can see what is available across all the halls of that specific branch for the week.**

    Acceptance Criteria (BDD Scenarios):  
Given I am on the screening listings page  
And there are screenings available for the week  
And there is a list of branches given for each theater company that is registered on the platform in the filters section  
And I can select for filtering one or more branches from the list of branches, where the total set of my selected branches can belong to one or more theatre companies (e.g. the Panthapath branch of Star Cineplex and the Jamuna Future Park branch of Blockbuster Cinemas can be selected together)  
When I select the theatre branches that I want to filter  
And click the Apply Filter button  
Then I will be shown all the screenings for all movies available across all halls of the specifically selected branches during the entire week.

4. **Child Story: As a theatre-goer, I want to filter screenings by day of the week, so that I can see all screenings available across all theatres on that specific day.**

    Acceptance Criteria (BDD Scenarios):  
Given I am on the screening listings page  
And there are screenings available for the week  
And the days of the week are enlisted where only the current day and upcoming days can be selected (i.e. previous days are not selectable)  
And I can pick one or more days from the available days for filtering  
When I pick the days of the week that I want to filter  
And click the Apply Filter button  
Then I will be shown all the screenings for all movies available across all theatres on that specific day(s) of the week.  

5. **Child Story: As a theatre-goer, I want to filter screenings by a range of time, so that I can see all screenings available across all theatres on all days within that specific time range.**

    Acceptance Criteria (BDD Scenarios):  
Given I am on the screening listings page  
And there are screenings available for the week  
And I can select the lower end and upper end of the time from an available time picker  
When I input either end or both ends of the time range that I want to filter  
And click the Apply Filter button  
Then I will be shown all the screenings for all movies available across all theaters on all days of the week within that specific time range.   E.g., when I select 4:00pm to 6:30pm, I will be shown a filtered list of screenings starting between 4pm and 6:30pm.

6. **Child Story: As a theatre-goer, I want to filter screenings by a range of ticket pricing, so that I can see all screenings available across all theatres during the entire week, given that the screening is offered within that price range.**

    Acceptance Criteria (BDD Scenarios):  
Given I am on the screening listings page  
And there are screenings available for the week  
And I can select the lower end and upper end of the price range from an available price picker  
When I input either end or both ends of the price range that I want to filter  
And click the Apply Filter button  
Then I will be shown all the screenings for all movies available across all theatre halls on all days of the week that meet that price criteria.  
For example, if hall 1 of the Panthapath branch of Star Cineplex has three two ticket prices (350Tk for regular seats and 550Tk for premium seats) for a screening of Zootopia on Thursday at 4:30pm, and if the price range that I filtered by is 300Tk - 400Tk, then hall 1 will show up in the filtered list as it has at least one seat type that meets the specified range.

7. **Child Story: As a theatre-goer, I want to filter screenings by a combination of all available filtering parameters.**

    Acceptance Criteria (BDD Scenarios):  
I will be able to apply any set of combinations of the filters detailed in the above child stories.

#### 3.1.10 Payment integration for tickets
**User Story : As a registered user , i want to make secure online payments for my booked movie tickets so that my booking can be confirmed without any issue.i want multiple payment options like : credit card,mobile banking,digital wallet and all payment ways to be secured**

Success : 

* The user selects a preferred payment method and will be able to completes the transaction successfully.


* The payment gateway processes the transaction , confirms the payment and returns a success response.


* The system generates a digital receipt and then  proceeds to ticket confirmation

Failure : 

* If the payment credentials are invalid, the system will display a message : “Invalid payment details.”


* If payment fails or is declined, user is notified: “Transaction failed. Please try again.”


* If there is any  network issues or timeout, the system will tell  the user to retry.

#### 3.1.11 Ticket Confirmation and QR Code Delivery
**User story : As a user, I want to receive a digital confirmation and a QR code for my booked ticket so that I can easily verify and enter the cinema hall without physical tickets.i want after my payment is verified,the system will show me a ticket id and QR code representing booking details**

Success:

* If the payment is  successful,the system displays  a confirmation page and QR code
* A confirmation email or SMS with the QR code is sent to the user.
* The ticket details is saved  in the user’s booking history for future viewing or reference

Failure : 
* If the system can not generate a QR code, then it will display an alert message: “Unable to generate ticket. Please contact support.”


* If email/SMS sending fails, the user is notified with alternative download options.


* If the seat becomes unavailable due to concurrent booking, a full refund is initiated automatically.


#### 3.1.12 Admin Dashboard for cinema
**User Story : As an admin, I want to manage cinema operations through a  dashboard so that I can monitor bookings, payments, schedules, and seat availability efficiently.i want to manage all cinema related operations from one window.**

Success : 

* The Admin logs in securely and will be able to accesses the dashboard.


* The dashboard displays real time information such as total bookings,revenue and seat occupancy rates.


* The admin can easily add, update, or remove movie listings and showtimes from the system

Failure : 

* If the admin enters incorrect login credentials, the system displays “Access denied.”


* If live data cannot be fetched due to a system issue, the dashboard shows: “Unable to load data. Please refresh.”


* If the admin attempts to delete a currently active movie schedule, the system displays a warning message asking for confirmation before proceeding.



### 3.1.13 Non-Functional Requirements (NFRs)
Non-functional requirements describe the system's quality standards, performance goals, and operational limits that go beyond the main features. These requirements apply to the entire cinema booking system, with special focus on security, ease of use, and the ability to handle multiple users since the system supports multiple theaters.

####  Performance Requirements
* **Load Handling:** The system should handle approximately **500 concurrent users** without lagging, aiming for response times under **5 seconds** for critical operations like searching movies or processing payments.
* **Real-Time Updates:** Real-time seat availability updates on the Seat Selection Interface must be reflected system-wide within **5 seconds**.
* **Database Query Speed:** Database checks for listings, availability, or statistics should be **quick**, even during peak operational hours.

####  Safety Requirements
* **Data Backup and Recovery:** User data (profiles, bookings) must be backed up **daily**, and the system must be recoverable in under **4 hours** in the event of a catastrophic crash.
* **Transaction Rollback:** The payment process must include a **rollback plan** to prevent users from being double-charged or losing funds due to transaction interruptions.
* **Error Alerting:** If a critical error occurs (e.g., overbooking a showtime), the system must immediately **alert** the appropriate theater management personnel.

#### Security Requirements
* **Data Encryption:** All sensitive information, including passwords and personally identifiable information, must be **encrypted** both in transit and at rest.
* **Role-Based Access Control (RBAC):** Access must be restricted based on user roles: **buyers** only see their own data, **theater owners** manage their specific branch data, and the **super-admin** has full system-wide viewing permissions.

#### Software Quality Attributes
* **Usability and Accessibility:** The system must be user-friendly with a responsive design for optimal viewing on both mobile phones and desktop computers, supporting both **English and Bengali** languages.
* **Reliability:** The platform should aim for **99% uptime**, with automated testing implemented to catch and prevent errors.
* **Maintainability:** The code must be **clean, well-documented**, and use Git for robust version control.
* **Portability:** The application must function correctly across major web browsers (Chrome, Firefox, Edge) and popular operating systems/devices (Windows, Android, iOS).

#### Business Rules
* **Refund Policy:** No refunds will be issued after **one hour prior to the showtime**.
* **Cancellation Policy:** Cancellations made within the allowable window must immediately **free up the reserved seats** for others to book.
* **Promo Code Management:** Promo codes are restricted for use at specific theaters, are **single-use per customer**, and expire **30 days** after issuance.
* **Age Verification:** Age-restricted movies require a quick **user verification check** at the time of booking.
* **Payment and Commission:** The platform takes a **10% commission cut** from the ticket price, and theaters are paid **weekly** through services like bKash or similar local payment methods.