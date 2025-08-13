# Welcome to the iwb25-217-yunera wiki!

**## BreastGuard Documentation**

## Project Overview
_BreastGuard is an AI-powered breast cancer detection system designed to make early detection accessible and accurate. The project combines modern web technologies with machine learning to provide a comprehensive healthcare solution._

**## Key Features:**

* Early breast cancer detection through AI image analysis
* Secure user authentication and data privacy
* Comprehensive patient history tracking
* Medical report generation
* User-friendly interfaces for patients and healthcare professionals

**## Technology Stack:**

* Frontend: React.js
* Backend: Node.js with Express
* Database: MongoDB
* Integration Layer: Ballerina
* Authentication: JWT
* Cloud Services: Various ML and healthcare APIs

**## System Architecture**
The BreastGuard system follows a three-tier architecture with an additional integration layer powered by Ballerina:

┌─────────────────┐     ┌───────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ React.js Frontend│────▶│ Node.js/Express  │────▶│    Ballerina    │────▶│ External APIs &  │
│  (UI Layer)      │◀────│ REST API Backend │◀────│ Integration     │◀────│ ML Services     │
└─────────────────┘     └───────────────────┘     └─────────────────┘     └─────────────────┘
                                   │
                                   ▼
                          ┌─────────────────┐
                          │    MongoDB      │
                          │   Database      │
                          └─────────────────┘


**## Frontend Layer:**

* Multiple React.js applications for different user interfaces
* Responsive design for all device types
* State management with React Context/Redux

**## Backend Layer:**

* RESTful API built with Node.js/Express
* JWT authentication and authorization
* MongoDB data management
* Business logic processing

**## Ballerina Integration Layer:**

* API orchestration between services
* Data transformation between systems
* Workflow automation
* Security gateway implementation

**## Database Layer:**

* MongoDB document storage
* User profiles and authentication
* Medical records and detection history
* System configuration

# API Endpoints Plan

_**## User Management**_
POST /api/users/register - Register new user
POST /api/users/login - Authenticate user
GET /api/users/profile - Get user profile
PUT /api/users/profile - Update user profile
POST /api/users/forgot-password - Password recovery

_**## Detection Service**_
POST /api/detection/upload - Upload medical image
POST /api/detection/analyze - Process uploaded image
GET /api/detection/result/:id - Get detection result
GET /api/detection/report/:id - Generate medical report

_**## History Management**_
GET /api/history - Get user detection history
GET /api/history/:id - Get specific detection record
DELETE /api/history/:id - Remove history record
GET /api/history/stats - Get detection statistics

_**## Healthcare Services**_
POST /api/healthcare/appointment - Schedule appointment
GET /api/healthcare/appointments - List appointments
GET /api/healthcare/records - Access medical records
POST /api/healthcare/consultation - Request consultation

**# Frontend Component Plan**
_BreastCancerDetection/frontend_

* src/
* ├── components/
* │   ├── Auth/
* │   │   ├── Login.js
* │   │   └── Register.js
* │   ├── Detection/
* │   │   ├── UploadImage.js
* │   │   ├── ProcessingStatus.js
* │   │   └── DetectionResult.js
* │   ├── History/
* │   │   ├── HistoryList.js
* │   │   └── HistoryDetail.js
* │   └── common/
* │       ├── Header.js
* │       ├── Footer.js
* │       └── LoadingSpinner.js
* ├── services/
* │   ├── api.js
* │   ├── auth.js
* │   └── detection.js
* ├── styles/
* │   └── main.css
* ├── App.js
* └── index.js

_## Frontend/_
* src/
* ├── components/
* │   ├── Dashboard/
* │   │   ├── Overview.js
* │   │   └── Stats.js
* │   ├── Navigation/
* │   │   ├── MainNav.js
* │   │   └── SideMenu.js
* │   └── common/
* │       ├── Header.js
* │       └── Footer.js
* ├── services/
* │   └── api.js
* ├── styles/
* │   └── main.css
* ├── App.js
* └── index.js

_## Healthcare/frontend_
* src/
* ├── components/
* │   ├── Appointments/
* │   │   ├── AppointmentForm.js
* │   │   └── AppointmentList.js
* │   ├── Records/
* │   │   ├── MedicalRecords.js
* │   │   └── RecordDetail.js
* │   └── common/
* │       ├── Header.js
* │       └── Footer.js
* ├── services/
* │   ├── api.js
* │   └── appointments.js
* ├── styles/
* │   └── main.css
* ├── App.js
* └── index.js 

**# installation Guide**
_Prerequisites_
* Node.js (v14 or higher)
* MongoDB (v4.4 or higher)
* Ballerina (v2023.10 or higher)
* Git

## Backend Setup
* Clone the repository

git clone https://github.com/nadunthilina/iwb25-217-yunera.git
cd iwb25-217-yunera

* Install backend dependencies

cd BreastCancerDetection/server
npm install

* Configure environment variables

cp .env.example .env
# Edit .env with your MongoDB URI and JWT secret

* Seed the database (optional)

npm run seed

* Start the server

npm run dev

**# Frontend Setup**

* Install frontend dependencies

cd ../frontend
npm install

* Configure environment variables

cp .env.example .env
# Edit .env with your API endpoint

* Start the development server

npm start

**# Ballerina Setup**

* Install Ballerina dependencies

cd ../../ballerina
bal build

* Configure Ballerina services

# Edit configuration files in config/ directory

* Run Ballerina services

bal run

_## Access the Application_
* Backend API: [http://localhost:5000](vscode-file://vscode-app/c:/Users/Acer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

* Frontend: [http://localhost:3000](vscode-file://vscode-app/c:/Users/Acer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

* Healthcare Portal: [http://localhost:3001](vscode-file://vscode-app/c:/Users/Acer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

* Main Portal: [http://localhost:3002](vscode-file://vscode-app/c:/Users/Acer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

**# Contribution Guidelines**
* Fork the repository
* Create a feature branch (git checkout -b feature/amazing-feature)
* Commit your changes (git commit -m 'Add some amazing feature')
* Push to the branch (git push origin feature/amazing-feature)
* Open a Pull Request

_## License_
This project is licensed under the MIT License - see the LICENSE file for details.



