#
# CareerSync – AI-Powered Career & Job Management Platform

CareerSync is a full-stack web application designed to simplify the job search and career management process. It provides a centralized platform for job seekers to explore opportunities, manage job applications, interact with companies, and enhance their career journey through AI-powered features.

The platform includes secure authentication, job management, real-time communication, and intelligent career assistance to create a seamless experience for both job seekers and companies.

## 🚀 Features

### 🔐 Authentication & Security
- User authentication and authorization
- Google OAuth 2.0 login integration
- Email verification
- OTP-based authentication
- Password reset functionality
- Two-Factor Authentication (2FA)
- Login history tracking
- Secure password hashing
- Rate limiting and security middleware

### 💼 Job Management
- Browse and explore job opportunities
- Job posting and management
- Job application management
- Application tracking
- Company-related job listings

### 🤖 AI-Powered Features
- AI-based career assistance
- Intelligent career guidance
- AI integration for job-related support

### 💬 Real-Time Communication
- Real-time chat functionality
- Chat room management
- Instant messaging using Socket.IO

### 🏢 Company Management
- Company profiles
- Company information management
- Company reviews and ratings

### 👤 User Management
- User profile management
- Account-related operations
- Secure user data handling

## 🛠️ Tech Stack

### Frontend
- Next.js
- React.js
- TypeScript
- Tailwind CSS
- Axios
- Framer Motion
- Lucide React
- Socket.IO Client

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- Socket.IO
- JWT (JSON Web Token)
- Passport.js
- bcryptjs
- Nodemailer
- OpenAI SDK

### Development & Tools
- Docker
- Docker Compose
- Git
- GitHub
- Nodemon

## 📂 Project Structure

\`\`\`
CareerSync/
├── careersync-frontend/
│   ├── app/
│   ├── components/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── careersync-backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── emails/
│   │   ├── jobs/
│   │   ├── middlewares/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── seeds/
│   │   ├── services/
│   │   └── utils/
│   ├── docker-compose.yml
│   ├── package.json
│   └── server.js
│
└── README.md
\`\`\`

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB or Docker
- Git

### 1. Clone the Repository

\`\`\`bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd CareerSync
\`\`\`

### 2. Setup the Backend

Navigate to the backend directory:

\`\`\`bash
cd careersync-backend
\`\`\`

Install dependencies:

\`\`\`bash
npm install
\`\`\`

### 3. Configure Environment Variables

Create a `.env` file inside the `careersync-backend` directory.

Configure the required environment variables:

\`\`\`env
PORT=5000
NODE_ENV=development

MONGO_URI=mongodb://localhost:27017/careersync

JWT_SECRET=your_jwt_secret
SESSION_SECRET=your_session_secret
ENCRYPTION_KEY=your_encryption_key

FRONTEND_URL=http://localhost:3000
FRONTEND_URLS=http://localhost:3000

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_CALLBACK_URL=your_google_callback_url

EMAIL_HOST=your_email_host
EMAIL_PORT=your_email_port
EMAIL_USER=your_email
EMAIL_PASSWORD=your_email_password
EMAIL_FROM=your_email_from

OPENROUTER_API_KEY=your_openrouter_api_key
\`\`\`

Note: Additional environment variables may be required depending on the enabled authentication, email, and AI features.

### 4. Start MongoDB

Using Docker Compose:

\`\`\`bash
docker compose up -d
\`\`\`

This starts a MongoDB container on port `27017`.

### 5. Run the Backend

Start the backend development server:

\`\`\`bash
npm run dev
\`\`\`

To run the backend in production mode:

\`\`\`bash
npm start
\`\`\`

### 6. Setup the Frontend

Open a new terminal and navigate to the frontend directory:

\`\`\`bash
cd careersync-frontend
\`\`\`

Install dependencies:

\`\`\`bash
npm install
\`\`\`

Start the frontend development server:

\`\`\`bash
npm run dev
\`\`\`

The frontend will typically be available at:

http://localhost:3000

## 🔗 API Documentation

CareerSync backend provides RESTful APIs for authentication, users, jobs, companies, applications, reviews, AI assistance, and chat functionality.

Swagger is integrated into the backend for API documentation.

Once the backend is running, access the Swagger documentation at the configured API documentation endpoint.

## 🔒 Security

CareerSync incorporates several security mechanisms:

- Password hashing using bcryptjs
- JWT-based authentication
- Google OAuth 2.0 authentication
- Email and OTP verification
- Two-Factor Authentication
- Rate limiting
- Secure session management
- Helmet security middleware

## 🎯 Project Objectives

- Simplify the job search process.
- Provide a centralized job application management system.
- Connect job seekers with companies.
- Enhance career development through AI assistance.
- Enable real-time communication between users.
- Improve the security and reliability of career-related services.

## 🔮 Future Enhancements

- AI-powered resume analysis
- Resume-to-job matching
- Personalized job recommendations
- Advanced job search filters
- Interview preparation assistance
- Career analytics dashboard
- Enhanced recruitment workflows

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Push your branch.
6. Submit a Pull Request.

## 📄 License

This project is licensed under the ISC License.

## 👨‍💻 Author

Developed as a full-stack career management and job platform project.

**CareerSync – Connecting Skills with Opportunities.**
