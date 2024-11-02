# Project Overview
*MusicMix_GDP-05* is a web-based music discovery platform that focuses on enhancing user experience with features like playlist creation, music sharing, and personalized recommendations. It provides an intuitive UI for music exploration and a backend designed for efficient data handling and scalability. The project aims to improve music streaming by enabling smooth navigation, responsive design, and features that make music discovery enjoyable and customized to user preferences. Additional technical details can be found in the project wiki.

## Tools and Services Used in MusicMix
### Frontend
- *JavaScript*: Primary language for building the user interface, ensuring interactivity and responsiveness.
- *HTML*: Defines the content and structure of web content, serving as the standard markup language for web documents.
- *CSS*: Styles and presents HTML content, making the UI visually appealing and responsive.

### Backend
- *Node.js*: JavaScript runtime environment for server-side scripting, providing scalability and high performance.
- *Express.js*: Web application framework used for creating RESTful APIs, handling routing, and middleware.

### Middleware
- *Express Middleware*: Processes requests, handles errors, manages authentication, and serves static files.

### Database
- *MongoDB*: NoSQL database for managing flexible, JSON-like data structures, ideal for scalable applications.
- *Cloudinary*: Stores music metadata, files, images, and user profile pictures.

### Notifications
- *Emails*: Uses Google SMTP server to send email notifications. Requires a Google account with "less secure app access" and "two-step verification" enabled. Consider using a dedicated account for development.

### Communication
- *Chat*: Socket.io enables real-time messaging between users.

### Testing & Development Tools
- *Jest*: JavaScript testing framework for running unit tests.
- *Postman*: Tool for API development and testing, allowing efficient debugging.
- *GitHub*: Platform for version control and collaboration.
- *IDE*: A code editor is required for development; Visual Studio Code (VSCode) is preferred due to its open-source nature and community support.

## Development Environment Setup

### Prerequisites
1. *Node.js & npm*: Install from the [Node.js Official Site](https://nodejs.org/).
2. *MongoDB*: Either install MongoDB locally or create an account on [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
3. *Git*: Set up from the [Git Official Site](https://git-scm.com/).

### Step-by-Step Guide
1. *Clone the Project Repository*:
    bash
    git clone https://github.com/ShivaniPandula/MusicMix_GDP-05.git
    cd MusicMix_GDP-05
    

2. *Install Dependencies*:
    bash
    npm install
    

3. *Add Environment Variables*:
   - In the root directory, create a .env file to store sensitive information. Include:
     - MONGODB_URI: Database connection string.
     - SMTP_USER: Google SMTP email.
     - SMTP_PASS: Google SMTP email password.
   - Example .env file:
     plaintext
     MONGODB_URI=your-mongodb-uri
     SMTP_USER=your-email
     SMTP_PASS=your-password
     

### Running the Code for Testing
- *Start the Server*:
    bash
    npm start
    
   - This runs the app on [http://localhost:8080](http://localhost:8080).

- *Run Tests*:
    bash
    npm test
    

- *Access Application*:
   - Open [http://localhost:8080](http://localhost:8080) in your browser to access the MusicMix application.