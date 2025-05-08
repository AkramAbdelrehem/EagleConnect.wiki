# Backend Services
## Purpose
This section outlines the backend services integrated into EagleConnect, including how each service is configured and used to support features such as authentication, analytics, and app logic.

## Authentication
Service Used: Firebase Authentication
### Method(s):

Email and Password

(Future support planned: Google or School ID-based login)

#### Configuration:

Authentication is enabled in Firebase Console.

After login, users are redirected to their home feed.

New users trigger a Firestore document creation with fields like UID, email, role, and school affiliation.

## Custom Rules/Logic:

Role-based navigation (e.g., Student vs. Teacher) is handled after authentication.

Custom Actions in FlutterFlow link user authentication with school selection and class enrollment.

## Cloud Functions 

Only one use of this and it is to delete any events that pass. For example any events that were set for today will auto delete at midnight.

## Database Security
Service Used: Firebase Firestore Rules

Rules Example:

`rules_version = '2';`
`service cloud.firestore {`
  `match /databases/{database}/documents {`
    `match /users/{userId} {`
      `allow read, write: if request.auth.uid == userId;`
    `}`
    `match /schools/{schoolId}/classes/{classId} {`
      `allow read: if request.auth != null;`
      `allow write: if request.auth.uid == resource.data.teacherId;`
    `}`
  `}`
`}`

## Security Practices:

All user-specific data is protected by UID-based rules.

Only teachers can edit their own class content.

Users cannot access data from other schools or roles unless authorized.

## Metrics / Analytics
Service Used: Firebase Analytics

* Tracked Metrics Include:

* User login frequency

* Page views (e.g., profile, class, club, feed)

* Post engagement (likes, comments, shares)

* Onboarding flow completion rates

* Retention (1, 7, 30-day activity)


