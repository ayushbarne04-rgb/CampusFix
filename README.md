# 🚀 CampusVerse – Your Smart Campus, One Platform

<p align="center">
  <strong>Transforming Campus Life Through AI and Smart Technology</strong>
</p>

<p align="center">
  An AI-powered integrated campus management platform designed to solve everyday student problems through intelligent, accessible, and innovative digital solutions.
</p>

---

## 📌 About the Project

**CampusVerse** is an integrated smart campus platform that brings multiple essential student services together in one place.

College students regularly face problems such as delayed complaint resolution, long queues at administrative departments, difficulty finding lost belongings, lack of career guidance, unavailability of library seats, and challenges in finding suitable teammates for projects.

CampusVerse addresses these challenges through six interconnected yet independently functioning modules.

Our vision is to create a smarter, more efficient, and student-friendly campus ecosystem.

## 🎯 Problem Statement

Traditional campus operations often depend on manual processes, disconnected systems, and physical interactions.

This results in:

- Delays in resolving student complaints.
- Long waiting times at college departments.
- Difficulty recovering lost belongings.
- Lack of personalized skill development guidance.
- Difficulty finding available library seats.
- Challenges in discovering compatible project teammates.

CampusVerse aims to digitize and simplify these everyday campus activities.

---

# ✨ Core Features – Six Smart Modules

## 1. CampusFix – Smart Campus Complaint Management

A digital complaint management system that connects students with college administration.

**Student Features:**
- Submit campus-related complaints.
- Upload photographs as evidence.
- Select complaint categories.
- Track complaint status.
- View complaint history.
- Receive status notifications.

**Admin Features:**
- View all submitted complaints.
- Assign complaints to departments.
- Update complaint status.
- Prioritize urgent complaints.
- Monitor pending and resolved complaints.
- View complaint analytics.

**Goal:** Improve transparency and accountability in campus complaint resolution.

## 2. QueueLess – Smart Virtual Queue Management

An intelligent digital queue system that eliminates unnecessary physical waiting.

**Student Features:**
- Select college departments.
- Generate virtual tokens.
- Track live queue position.
- View estimated waiting time.
- Receive turn notifications.
- Generate QR-based tokens.
- Cancel active tokens.

**Admin Features:**
- Manage departments and counters.
- Call the next token.
- Recall or skip tokens.
- Complete service requests.
- Pause and resume queues.
- Monitor waiting times.

**Advanced Features:**
- AI-powered waiting-time prediction.
- Smart queue optimization.
- Real-time queue synchronization.
- Public queue display.

**Goal:** Reduce waiting time and overcrowding in college departments.

## 3. SkillBridge AI – AI-Powered Student Career Development

An AI-powered platform that helps students identify skill gaps and develop career-ready skills.

**Features:**
- Student skill profiles.
- AI-based skill-gap analysis.
- Personalized learning roadmaps.
- AI career assistant.
- Learning resource recommendations.
- Project suggestions.
- Portfolio management.
- Internship discovery.
- Mentor connections.
- Skill progress analytics.

**Example:**

A student wants to become a Full Stack Developer.

SkillBridge AI analyzes their existing skills, identifies missing technologies, and generates a personalized learning roadmap.

**Goal:** Help students bridge the gap between academic knowledge and industry requirements.

## 4. Lost & Found AI – Intelligent Lost Item Recovery

An AI-powered platform that helps students recover lost belongings within the campus.

**Features:**
- Report lost belongings.
- Report found belongings.
- Upload item photographs.
- AI-powered item matching.
- Image-based item analysis.
- Similarity score and match explanations.
- Real-time match notifications.
- Secure student communication.
- Ownership verification.
- Admin claim management.

**Example:**

A student reports a lost black laptop bag.

Another student reports finding a similar bag in the college library.

Lost & Found AI compares the descriptions, photographs, dates, and locations to identify a potential match.

**Goal:** Make recovering lost belongings faster, easier, and safer.

## 5. Library Seat Management – Smart Library Reservation

A digital library seat management system that helps students find and reserve available study spaces.

**Features:**
- View available seats.
- Real-time seat availability.
- Reserve library seats.
- View reservation details.
- Check-in and check-out.
- Cancel reservations.
- View booking history.
- Admin seat management.
- Monitor library occupancy.

**Advanced Features:**
- QR-based seat check-in.
- Automatic reservation expiry.
- Occupancy analytics.
- Seat utilization reports.

**Goal:** Improve library space utilization and eliminate unnecessary searching for available seats.

## 6. TeamUp – AI-Powered Project Teammate Finder

An intelligent collaboration platform that helps students find teammates based on their skills, interests, and project requirements.

**Features:**
- Create student skill profiles.
- Discover potential teammates.
- Match students based on technical skills.
- Match based on interests and goals.
- Create project groups.
- Post project requirements.
- Send collaboration requests.
- Accept or reject invitations.
- View team profiles.
- Find complementary skills.

**Example:**

A student knows React and wants to build a hackathon project.

TeamUp recommends students with complementary skills such as Python, AI/ML, backend development, and UI/UX design.

**Goal:** Make student collaboration easier and encourage interdisciplinary teamwork.

---

# 🛠️ Technology Stack

The project uses modern web technologies to create a responsive and scalable application.

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Styling | Tailwind CSS |
| Backend | Node.js |
| API | Express.js |
| Database | Firebase Firestore / MongoDB (depending on module integration) |
| Authentication | Firebase Authentication |
| AI Integration | Gemini API |
| Real-time Updates | Firebase Firestore |
| Charts | Recharts |
| Version Control | Git & GitHub |

*Note: The actual implementation should reflect the technologies configured in the repository.*

---

# 🏗️ System Architecture

CampusVerse follows a modular architecture where each module handles a separate campus problem.

```text
                 CAMPUSVERSE
                      |
          --------------------------
          |                        |
      Student Panel             Admin Panel
          |                        |
          --------------------------
                      |
              Module Selection
                      |
     ---------------------------------------
     |          |          |               |
  CampusFix  QueueLess  SkillBridge AI  Lost & Found AI
     |          |          |               |
     ---------------------------------------
                      |
             Other Smart Modules
                      |
            Shared Infrastructure
                      |
       Authentication / Database / APIs
```

Each module has its own features, workflows, and data management.

---

# 👥 User Roles

### Student
- Access student dashboard.
- Use campus services.
- Submit complaints.
- Book virtual tokens.
- Develop skills.
- Report lost and found items.
- Reserve library seats.
- Discover project teammates.

### Administrator
- Manage campus operations.
- Monitor student activities.
- Resolve complaints.
- Control queues.
- Manage reports.
- Verify ownership claims.
- Manage library seats.
- Monitor system analytics.

---

# ⚙️ Installation and Setup

Follow these steps to run CampusVerse locally.

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project folder

```bash
cd CampusVerse
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the appropriate project directory.

Example:

```env
PORT=5000

VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id

GEMINI_API_KEY=your_gemini_api_key

MONGODB_URI=your_mongodb_connection_string
```

Only configure variables required by your actual implementation.

**Important:** Never commit API keys, passwords, private credentials, or production secrets to GitHub. Keep server-side secrets on the backend.

### 5. Start the development server

For a frontend project:

```bash
npm run dev
```

For a backend project, if configured:

```bash
npm run server
```

The commands may vary depending on the repository configuration.

### 6. Open the application

Visit the local development URL displayed in your terminal.

---

# 📂 Project Structure

The following is a suggested modular organization. Adapt it to the actual repository.

```text
CampusVerse/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── modules/
│   │   │   ├── CampusFix/
│   │   │   ├── QueueLess/
│   │   │   ├── SkillBridgeAI/
│   │   │   ├── LostFoundAI/
│   │   │   ├── LibrarySeat/
│   │   │   └── TeamUp/
│   │   ├── services/
│   │   ├── hooks/
│   │   └── App.jsx
│   │
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   ├── services/
│   └── server.js
│
├── .gitignore
└── README.md
```

---

# 🔐 Security Features

CampusVerse aims to provide a secure student environment through:

- Role-based access control.
- Protected routes.
- Authentication.
- Input validation.
- Secure API integration.
- Database access restrictions.
- Environment-based secret management.
- Student data privacy.

---

# 🌟 What Makes CampusVerse Different?

| Traditional Campus System | CampusVerse |
|---|---|
| Manual complaint handling | Digital complaint tracking |
| Physical queues | Virtual token management |
| General career guidance | AI-powered skill-gap analysis |
| Manual lost-item searching | AI-powered item matching |
| Manual seat searching | Digital seat availability |
| Finding teammates manually | Intelligent skill-based matching |

CampusVerse brings these services into a unified student-focused platform.

---

# 🚀 Future Enhancements

- Mobile application for Android and iOS.
- Advanced AI-based campus analytics.
- Predictive campus resource management.
- Voice-enabled campus assistant.
- Multilingual AI support.
- Smart campus IoT integration.
- Automated notification system.
- Integration with college ERP systems.
- Advanced recommendation algorithms.

---

# 🎯 Project Impact

CampusVerse aims to:

1. Reduce administrative delays.
2. Improve student convenience.
3. Encourage skill development.
4. Improve campus resource utilization.
5. Promote collaboration among students.
6. Create a more transparent campus ecosystem.

---

# 👨‍💻 Developed For

**Hack2Skill Hackathon**

**Project Name:** CampusVerse

**Tagline:** Your Smart Campus, One Platform.

**Project Category:** AI / Smart Campus / Education Technology

---

# ❤️ Our Vision

We believe technology should make everyday student life simpler.

CampusVerse is more than a collection of digital tools. It is an attempt to create a connected, intelligent, and student-friendly campus ecosystem.

**One Campus. Six Smart Solutions. Infinite Possibilities.**

---

<p align="center">
  <strong>Built with ❤️ for Smarter Campuses.</strong>
</p>
