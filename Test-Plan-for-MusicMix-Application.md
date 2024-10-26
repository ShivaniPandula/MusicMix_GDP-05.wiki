
## 1. Introduction
This test plan outlines the approach for testing the MusicMix application, focusing on key functionalities like user authentication, profile management, music playback, playlist management, and social interaction. The primary goals are to ensure the application meets its functional requirements and provides a smooth user experience. Constraints include limited time for non-functional testing and resource limitations for offline playback and cross-platform compatibility. The plan prioritizes testing core features, with advanced features scheduled for future iterations.

## 2. References
MusicMix is a comprehensive music streaming platform designed to provide users with seamless access to a vast library of songs, artists, and playlists. It allows users to discover new music, create and manage their own playlists, and interact with friends and influencers in a social music community. The app offers personalized music recommendations, offline playback, and a robust administrative system for managing content and users.

- [Link to Functional Requirements](https://github.com/ShivaniPandula/MusicMix_GDP-05/wiki/Functional-Requirements-List-(Iteration-2))

## 3. Features to be Tested

| **Feature Description**             | **List of Functional Requirements**                                           |
| ----------------------------------- | ----------------------------------------------------------------------------- |
| User Authentication and Registration | FR 1.1 (User registration), FR 1.2 (User login), FR 1.3 (Remember Me option)   |
| Password Reset                      | FR 2.1 (Secure password reset), FR 2.2 (Password reset email)                 |
| User Profile Management             | FR 3.1 (Create/update profiles), FR 3.2 (Edit personal information), FR 3.3 (Upload profile picture) |
| Music Discovery and Playback        | FR 4.1 (Access music library), FR 4.2 (Playback controls), FR 4.3 (View additional track details) |
| Playlist Creation and Management    | FR 5.1 (Create/edit playlists), FR 5.2 (Reorder/delete playlists), FR 5.3 (Share playlists) |
| Social Interaction                  | FR 6.1 (Follow artists and friends), FR 6.2 (Share music and playlists)       |
| Personalized Recommendations        | FR 7.1 (Receive personalized recommendations), FR 7.2 (Curated playlists and genre-based recommendations) |

## 4. Features Not to be Tested

| **Feature Description**             | **List of Functional Requirements**                                           |
| ----------------------------------- | ----------------------------------------------------------------------------- |
| Offline Playback                    | FR 8.1 (Download music for offline playback)                                  |
| Admin - User Management             | FR 9.1 (Admin account management), FR 9.2 (Authentication logs)               |

### Explanation:
- **Offline Playback (FR 8.1)**: This feature is not critical for the initial release. The focus is on real-time mixing and sharing functionalities, while offline features will be tested in future iterations based on demand.
- **Admin - User Management (FR 9.1, FR 9.2)**: Admin functionalities are not core to the current user-facing experience. These will be tested in later releases when more emphasis is placed on the app's admin operations.

## 5. Test Approach

### Tools
- **JUnit** for unit testing.
- **Selenium** for UI testing.
- **Postman** for API testing.

### Methods
- **Unit Testing**: Verifies individual components like user registration, profile management, and playlist creation.
- **UI Testing**: Ensures proper functionality of web elements and overall user experience across browsers and devices.
- **API Testing**: Validates backend services like user authentication, playlist management, and music discovery.

## 6. Test Deliverables

### 1. User Authentication and Registration Testing

- **How it will be tested**: Verifying user registration, login, password reset, and "Remember Me" functionality.
- **Test Cases**: Valid/invalid registration, successful/unsuccessful login, and password reset flow.
- **Pass/Fail Criteria**: The system must allow successful registration, login, and password reset, with appropriate error messages for invalid input.

### 2. User Profile Management Testing

- **How it will be tested**: Profile creation, updating, and image uploads.
- **Test Cases**: Valid/invalid profile information, profile picture uploads, and profile updates.
- **Pass/Fail Criteria**: Users should be able to create, edit, and view profiles without errors, with proper validation for input fields.

### 3. Music Discovery and Playback Testing

- **How it will be tested**: Accessing the music library, playback controls, and viewing track details.
- **Test Cases**: Playing/pausing music, changing volume, and viewing album details.
- **Pass/Fail Criteria**: Music playback should be uninterrupted, and playback controls should function smoothly.

### 4. Playlist Creation and Management Testing

- **How it will be tested**: Creating, editing, reordering, and sharing playlists.
- **Test Cases**: Playlist creation, editing, and sharing.
- **Pass/Fail Criteria**: Playlists should be created, managed, and shared without issues.

### 5. Social Interaction Testing

- **How it will be tested**: Following artists, sharing music, and viewing activity updates.
- **Test Cases**: Following users, sharing playlists, and viewing activity feeds.
- **Pass/Fail Criteria**: Users should be able to follow others and share music with no errors.

### 6. Personalized Recommendations Testing

- **How it will be tested**: Recommendation system based on user behavior and curated playlists.
- **Test Cases**: Verifying that recommendations match user preferences and tracking behavior for future suggestions.
- **Pass/Fail Criteria**: Recommendations should be relevant and continually improve based on user behavior.

### 7. Offline Playback Testing

- **How it will be tested**: Downloading and playing music offline.
- **Test Cases**: Music download and offline playback functionality.
- **Pass/Fail Criteria**: Offline playback should work correctly for downloaded content.

## Task Management

### 1. User Authentication and Registration

| Requirement | Test Case Description                            | Test Type | Person Responsible   | Completed        |
|-------------|---------------------------------------------------|-----------|----------------------|------------------|
| FR 1.1      | Test user registration with valid input           | API       | Shivani Goud Pandula  | November 10, 2024 |
| FR 1.1      | Handle errors for incomplete registration fields  | Unit      | Shivaram Reddy Palla  |  November 11, 2024 |
| FR 1.2      | Verify login functionality with valid credentials | Unit       | Srinadh Bokkisam      |  November 11, 2024 |
| FR 1.2      | Test login with incorrect credentials             | Unit       | Sayendranadh Chowdary |  November 11, 2024 |
| FR 1.3      | Validate "Remember Me" option                     | UI        | Rajkumar Chigurupati  | November 15, 2024 |

### 2. Password Reset

| Requirement | Test Case Description                             | Test Type | Person Responsible    | Completed        |
|-------------|----------------------------------------------------|-----------|-----------------------|------------------|
| FR 2.1      | Test secure password reset functionality           | Unit      | Sathvik Cheruku        | November 18, 2024 |
| FR 2.2      | Validate email sending for password reset          | API       | Sayendranadh Chowdary  | November 18, 2024 |

### 3. User Profile Management

| Requirement | Test Case Description                             | Test Type | Person Responsible   | Completed        |
|-------------|----------------------------------------------------|-----------|----------------------|------------------|
| FR 3.1      | Test profile creation and updating                 | Unit      | Shivani Goud Pandula  | November 27, 2024 |
| FR 3.2      | Test editing of personal information               | Unit        | Rajkumar Chigurupati  | November 28, 2024 |
| FR 3.3      | Verify profile picture upload functionality        | API        | Srinadh Bokkisam      | November 29, 2024 |

### 4. Music Discovery and Playback

| Requirement | Test Case Description                             | Test Type | Person Responsible    | Completed        |
|-------------|----------------------------------------------------|-----------|-----------------------|------------------|
| FR 4.1      | Test music library access                          | API       | Sayendranadh Chowdary  | November 30, 2024 |
| FR 4.2      | Verify playback controls                           | UI        | Sathvik Cheruku        | November 31, 2024 |
| FR 4.3      | Verify album artwork display                       | UI        | Shivaram Reddy Palla   | November 21, 2024  |

### 5. Playlist Creation and Management

| Requirement | Test Case Description                             | Test Type | Person Responsible    | Completed        |
|-------------|----------------------------------------------------|-----------|-----------------------|------------------|
| FR 5.1      | Test playlist creation functionality               | Unit        | Srinadh Bokkisam       | November 22, 2024  |
| FR 5.2      | Test playlist editing                              | Unit        | Rajkumar Chigurupati   | November 23, 2024  |
| FR 5.3      | Test playlist sharing feature                      | API       | Sathvik Cheruku        | November 24, 2024  |

### 6. Social Interaction

| Requirement | Test Case Description                             | Test Type | Person Responsible     | Completed        |
|-------------|----------------------------------------------------|-----------|------------------------|------------------|
| FR 6.1      | Test following artists                             | API        | Sayendranadh Chowdary   | November 25, 2024  |
| FR 6.2      | Test sharing music                                 | API       | Shivani Goud Pandula    | November 26, 2024  |
| FR 6.3      | Test sharing like/dislike                                 | API       | Shivani Goud Pandula    | November 27, 2024  |

### 7. Personalized Recommendations

| Requirement | Test Case Description                             | Test Type | Person Responsible    | Completed        |
|-------------|----------------------------------------------------|-----------|-----------------------|------------------|
| FR 7.1      | Verify personalized recommendations based on user behavior | Unit   | Shivaram Reddy Palla  | November 27, 2024  |
| FR 7.2      | Verify curated playlists for genres                | API       | Sathvik Cheruku        | November 28, 2024  |
