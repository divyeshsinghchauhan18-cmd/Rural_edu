Rural-Edu: E-Learning Platform (MERN Stack)

Rural-Edu is a full stack e-learning platform where instructors publish courses and students enroll, pay, learn, and track their progress. It is built with MongoDB, Express.js, React.js, and Node.js (MERN), and aims to make quality learning content easier to reach for students in rural areas.

Live demo: https://rural-edu-ten.vercel.app
Author: Divyesh Singh Chauhan

Credits

This project was built using the open-source StudyNotion / Ruraledu MERN project as a reference. I studied its architecture, then customized, extended, configured, and deployed it myself. The original project is by AnishAwadh. The changes I made are listed under My Contributions.

Features

Students

Sign up and log in with email and password, with OTP email verification
Forgot and reset password flow
Browse the course catalog by category
Add courses to a cart and pay through Razorpay
Watch course videos and track progress per lesson
Rate and review courses
Edit profile and change password

Instructors

Dashboard with course statistics
Create, edit, and publish courses
Course builder with sections and sub-sections (video lessons)
Manage uploaded media

Platform

Role-based access control for student, instructor, and admin
JWT authentication with bcrypt password hashing
Image and video storage on Cloudinary
Transactional emails (OTP, password update, enrollment, payment success) through Nodemailer
Tech Stack
Layer	Technologies
Frontend	React.js, Redux Toolkit, React Router, Tailwind CSS, Axios
Backend	Node.js, Express.js, JWT, bcrypt, Nodemailer
Database	MongoDB with Mongoose (9 models)
Services	Razorpay (payments), Cloudinary (media), Vercel (frontend hosting)
Project Structure
StudyNotion-main/
├── public/
├── src/                  # React frontend
│   ├── components/       # Reusable and feature components
│   ├── pages/            # Home, Catalog, CourseDetails, Dashboard, ViewCourse, ...
│   ├── services/         # API connector and API operations
│   ├── slices/           # Redux Toolkit slices
│   └── reducer/
└── server/               # Node.js and Express backend
    ├── config/           # Database, Cloudinary, Razorpay
    ├── controllers/      # Auth, Course, Section, Payments, Profile, ...
    ├── middleware/       # auth, isStudent, isInstructor, isAdmin
    ├── models/           # User, Profile, Course, Section, Subsection, Category, ...
    ├── routes/           # user, profile, Course, Payments, Contact
    ├── mail/templates/   # Email templates
    └── utils/
API Overview

Base URL: /api/v1

Route group	Examples
/auth	sendotp, signup, login, reset-password-token, reset-password
/profile	getUserDetails, getEnrolledCourses, instructorDashboard
/course	getAllCourses, getCourseDetails, createCourse, editCourse, addSection, addSubSection, createRating, updateCourseProgress
/payment	capturePayment, verifyPayment, sendPaymentSuccessEmail
/reach	Contact form

Protected routes use the auth middleware, plus isStudent, isInstructor, or isAdmin where a role is required.

Getting Started
Prerequisites
Node.js and npm
A MongoDB database (local or MongoDB Atlas)
Cloudinary, Razorpay (test mode), and email (SMTP) accounts
1. Clone the repository
bash
git clone https://github.com/divyeshsinghchauhan18-cmd/Rural_edu.git
cd Rural_edu/StudyNotion-main
2. Install dependencies
bash
npm install
cd server && npm install && cd ..
3. Set up environment variables

Create server/.env:

env
PORT=4000
MONGODB_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

MAIL_HOST=smtp.gmail.com
MAIL_USER=your_email
MAIL_PASS=your_email_app_password

RAZORPAY_KEY=your_razorpay_key_id
RAZORPAY_SECRET=your_razorpay_key_secret

FOLDER_NAME=your_cloudinary_folder
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret

Create .env in the StudyNotion-main folder:

env
REACT_APP_BASE_URL=http://localhost:4000/api/v1
REACT_APP_RAZORPAY_KEY=your_razorpay_key_id

Never commit .env files or put secrets directly in source code.

4. Run the app
bash
npm run dev

This starts the React client on http://localhost:3000 and the API server on http://localhost:4000.

To run them separately: npm start for the client and npm run server for the backend.

My Contributions
Set up deployment of the React frontend on Vercel and configured CORS for the production and local origins
Customized the branding, navbar, and footer
Updated the course details page
Fixed issues in the password reset and payment flows
Added a GitHub Actions workflow for npm packages
Screenshots

Add screenshots of the home page, catalog, course page, and instructor dashboard here.

Future Improvements
Admin dashboard and platform-wide analytics
Wishlist
Automated tests for the API and UI
Low-bandwidth mode and offline-friendly content for rural users
License

Released under the ISC license. See the credits section for the original project.

Contact

Divyesh Singh Chauhan | divyeshsinghchauhan001@gmail.com | LinkedIn | GitHub
