## Frontend Architecture
Built using FlutterFlow, the frontend is modular and responsive. The design is first drafted in Figma and then implemented using FlutterFlow's visual editor and Dart custom actions.

### Key Components
Pages:  Feed, Messaging, Grades/Classes, and Calendar 

### Widgets:

* Button: For liking posts, submitting forms, switching tabs, ect.

* TextField: For login and class code entry

* ListView: For scrollable post feeds, classes, ect.

* Interaction: The frontend communicates with Firebase services to authenticate users and fetch/store real-time data.


## Backend Architecture
The backend uses Firebase, providing:

* Firebase Authentication: Manages user login and registration

* Firestore: Stores user data, posts, classes, comments, likes

* Firebase Analytics: Tracks usage, retention, and feature engagement

### User Data Stored

Stored Fields Include:

* Email, username, profile photo, UID

* Joined classes, school affiliation

* Activity logs and interaction history

### Event Data Stored

Stored Fields Include:

* Event Title – Name of the event (e.g., "Math Exam", "Club Meeting")

* Event Description – Optional details about the event

* Date & Time – When the event is scheduled to occur

* Location – (Optional) Physical or virtual location of the event

* Event Type 

* Creator Reference – UID or document reference of the user who created the event

* Timestamps – Creation and last updated times for sorting and filtering

### Classes Data Stored

Stored Fields Include:

* Class Name – Display name for the class (e.g., "Algebra 1 - Period 3")

* Class Code – Unique join code for students to access the class

* Teacher Reference – Document reference or UID of the class creator

* Student References – List of UIDs or document references for enrolled students

* Class Description – Optional field describing the class purpose or syllabus

* School Reference – Ties the class to its associated school

* Class Posts – Collection reference for posts and announcements within the class

* Class Color - Gives teachers the flexibility to update class color

* Timestamps – For creation and last update

* Assignments - sub collection holds all assignments

* Grades - sub collection that holds the grades for each assignment for each student

This structure allows teachers to manage class-specific content, and students.

### Feed Data Stored
Stored Fields Include:

* Post Content – Main text or message of the post

* Post Type – Indicates where the post appears (Global, Class, Club)

* Creator Reference – UID or document reference of the user who created the post

* Timestamp – When the post was created (used for sorting)

* Media URL – Optional image or file attached to the post

* Target Reference – Links post to its relevant class, club, or global context

* Likes – List of UIDs who liked the post

* Comments – Subcollection of comment documents tied to the post

This structure supports real-time updates and personalized feed filtering based on user role and group affiliations.

## Summary
EagleConnect combines FlutterFlow for frontend UI and Firebase for backend services, creating a secure and scalable platform. It enables seamless school communication, real-time interaction, and actionable analytics to enhance engagement across the school community.

