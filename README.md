# Van Alen Institute Public Art Impact Measurement System

## Project Overview
The Van Alen Institute, a nonprofit organization dedicated to inclusive urban design, is launching two community-led public art installations in Spring 2025. To measure the impact of these installations, a data collection application is being developed to facilitate real-time data gathering, survey inputs, and observational logging at installation sites. This system will provide automated data analysis, visualization tools, and reporting capabilities, allowing stakeholders to make data-driven decisions and advocate for further community-focused public art initiatives.

## Features
- **Real-time Data Collection**: Users can input survey responses and observational logs directly from installation sites.
- **Automated Data Analysis**: The system processes collected data to generate meaningful insights.
- **Visualization Tools**: Interactive charts and graphs for a clear representation of engagement metrics.
- **Reporting Capabilities**: Generate reports for stakeholders to assess project impact.
- **User-Friendly Interface**: Intuitive design for ease of use by community partners and researchers.

## Tech Stack
- **Frontend**: React
- **Backend**: Python Flask
- **Database**: Firestore (NoSQL)

## 📦 VAI DataSystem – Local Setup Instructions

### ✅ Prerequisites

Install the following tools:

* **Node.js and npm**

  * Recommended via Homebrew: [https://formulae.brew.sh/formula/node](https://formulae.brew.sh/formula/node)
  * Additional guide: [Install Node.js and npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

* **Python 3 (latest)**

  * Download: [https://www.python.org/downloads/](https://www.python.org/downloads/)

* **Git**

  * Download: [https://git-scm.com/downloads](https://git-scm.com/downloads)

You will also need:

* A **Google account** (for Firebase)
* A **GitHub account** (to fork and access the repository)

---

### 📁 Setting Up the Project Locally

#### 1. Fork and Clone the Repository

* Repository: [https://github.com/iden-a/VAI-DataSystem](https://github.com/iden-a/VAI-DataSystem)
* Click the **"Fork"** button in GitHub
* After forking, clone it:

  ```bash
  git clone git@github.com:your-username/VAI-DataSystem.git
  cd VAI-DataSystem
  ```

---

### 🌐 Frontend Setup

```bash
cd frontend
npm install
touch .env
```

* In your `.gitignore`, ensure it includes:

  ```
  **/.env
  ```

* If you accidentally push your `.env`:

  ```bash
  git rm --cached frontend/.env
  git commit -m "remove .env from tracking"
  git push
  ```

* To run the frontend server:

  ```bash
  npm run dev
  ```

---

### 🔥 Firebase / Firestore Setup

#### 🔧 Video Guide (watch up to 3:35): [Firebase Setup Video](#)

#### 1. Create Firebase Project

* Go to: [Firebase Console](https://console.firebase.google.com)
* Project name: `VAI-DataSystem`
* Use default settings

#### 2. Set Up Firestore Database

* Navigate to **Build > Firestore Database**
* Click **Next**, select **Start in production mode**, then click **Create**

#### 3. Generate Service Account Key

* Go to **Project Settings > Service Accounts**
* Click **Generate new private key**
* A `.json` file will be downloaded
* Rename it to: `firebase_key.json`
* Move it into your backend directory:

  ```
  backend/app/firebase_key.json
  ```

#### 4. Enable Authentication

* Navigate to **Build > Authentication > Sign-in Method**
* Enable **Email/Password**
* Click **Save**

#### 5. Register the Web App

* Go to **Project Settings > Your Apps**
* Click the `</>` Web icon
* App name: `VAI-Web`
* Uncheck/Skip Firebase Hosting for now
* Copy the generated `firebaseConfig` object

#### 6. Update `.env` in `frontend/`

* Add the values from `firebaseConfig` like so:

  ```
  VITE_API_KEY=your-api-key
  VITE_AUTH_DOMAIN=your-auth-domain
  ...
  ```

---

### 🖥️ Backend Setup

```bash
cd ..
cd backend
python3 -m venv venv
source venv/bin/activate      # Mac/Linux
# OR
venv\Scripts\activate         # Windows

pip install -r requirements.txt
touch .env
```

#### Add the following to `backend/.env`:

```
FIREBASE_KEY_PATH=app/firebase_key.json
FRONTEND_URL=http://localhost:5173
```

#### Ensure your `.gitignore` includes:

```
venv/
.env
app/firebase_key.json
app/__pycache__/
```

#### Run the Backend:

```bash
python3 run.py
```

---

### ✅ Running the Full App Locally

* **Frontend**:

  ```bash
  cd frontend
  npm run dev
  ```

* **Backend**:

  ```bash
  cd backend
  source venv/bin/activate
  python3 run.py
  ```

VAI DATASYSTEM – DEPLOYMENT INSTRUCTIONS
Frontend Deployment (Vite & React)
Deploying to Vercel
1. Go to Vercel.
2. Sign up and connect your GitHub repository.
3. Select the frontend/ folder as the project root.
Add environment variables in the Vercel dashboard under "Settings" > "Environment Variables":
Example:
VITE_FIREBASE_API_URL=https://your-production-api-url.com
VITE_FIREBASE_PROJECT_ID=your-production-project-id
Vercel will automatically build and deploy the site upon pushing to GitHub.
Local build (Optional):
cd frontend
npm run build
This generates a dist/ folder with your production static files.
Frontend Deployment (Flask & Python)
Deploying to Render:
1. Go to Render.
2. Sign up and connect your GitHub repository.
3. Create a New Web Service:
o Root Directory: backend/
o Environment: Python 3
o Build Command:
pip install -r requirements.txt
o Start Command:
gunicorn run:app

4. (Install gunicorn by adding it to your requirements.txt if needed.)
5. Add Environment Variables:
o FIREBASE_KEY_PATH=app/firebase_key.json
o FRONTEND_URL=https://your-frontend-production-url.com
6. Upload your firebase_key.json securely or manage credentials through Render secrets.
Firebase Setup (Production)
• Ensure Firestore Database Rules are secured.
• Enable Email/Password Authentication.
• Update Authorized Domains under Authentication Settings to include your frontend's production
URL.

24

Additional Notes
• CORS: Install and configure flask-cors if your frontend and backend are on different domains.
• Security: Do not expose sensitive keys. Use environment variables.
• Custom Domain (Optional): Configure a custom domain through Vercel and Render settings.
After Deployment
• Verify user login and database reads/writes.
• Confirm frontend and backend URLs are working correctly.
• Monitor deployment logs for any issues.
Rollback Strategy
Frontend (Vercel)
1. Revert to the previous commit or branch in GitHub.
2. Vercel will auto-deploy the last working state.
3. Alternatively, trigger redeployment from Vercel dashboard using the previous deployment.
Backend (Render)
1. In Render dashboard, roll back to the last successful deploy from the "Deploys" tab.
2. Revert GitHub repository to a stable commit and redeploy.
3. Restore previous environment variables if any changes were made.
Firebase
• Revert Firestore rules to a prior saved state if needed.
• Disable or undo changes to authentication methods or authorized domains if problems occur.