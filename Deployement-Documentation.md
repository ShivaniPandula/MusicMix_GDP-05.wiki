# Requirements for Deploying Music Mix

## Prerequisites
- *Render account*: [Sign up on Render](https://render.com/) if you don’t have an account.
- *GitHub or GitLab repository*: Store your project code in a GitHub or GitLab repository, as Render supports deployment directly from these repositories.

---

## Steps to Deploy MusicMix_GDP-05 on Render

### Step 1: Set Up MongoDB
1. *Use MongoDB Atlas*:
   - Create a free MongoDB Atlas account if you don’t already have one: [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
   - Set up a new cluster, create a database, and add a collection for MusicMix_GDP-05.
   - *Note*: Copy the connection URI (e.g., mongodb+srv://username:password@cluster0.mongodb.net/database_name) for use in the .env file during Render deployment.

### Step 2: Push Code to GitHub
1. *Initialize a Git Repository*:
   - If the project isn’t already in a Git repository, initialize one and push your code to GitHub.

### Step 3: Create a Web Service on Render
1. *Create a New Web Service*:
   - Go to your Render dashboard and select *New > Web Service*.
   - Connect to GitHub or GitLab, authorizing Render to access your repository.
   - Choose the MusicMix_GDP-05 repository and select the branch to deploy (typically main).

2. *Configure Service Settings*:
   - *Name*: Name your service (e.g., musicmix-service).
   - *Region*: Choose a region closest to your target audience for optimal performance.
   - *Build Command*: Set npm install to install dependencies.
   - *Start Command*: Set npm start to run your application.

3. *Set Environment Variables*:
   - In the Environment Variables section, add each variable from your .env file:
     - MONGODB_URI: MongoDB connection string.
     - SMTP_USER: SMTP username.
     - SMTP_PASS: SMTP password.
   - Click *Add Environment Variable* after each entry.

4. *Choose an Instance Type*:
   - Select a free or paid instance type based on project requirements.

### Step 4: Deploy the Application
1. *Deploy the Service*:
   - Click *Create Web Service*. Render will begin the deployment by pulling your code from the repository, installing dependencies, and starting the application.
   - After deployment, a green status indicates that the service is live.

2. *Access Your Application*:
   - Render provides a URL (e.g., https://musicmix-service.onrender.com) where your application is hosted. Access your MusicMix app through this URL.