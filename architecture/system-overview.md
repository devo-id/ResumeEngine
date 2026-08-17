# System Overview

Here is a quick look at how ResumeEngine is put together. It's a standard MERN stack app (MongoDB, Express, React, Node.js), but set up to handle AI streaming and PDF generation reliably.

## The Big Picture

The whole project lives in one repository using NPM Workspaces. This keeps everything organized and makes sure the frontend and backend agree on the data structure.

```mermaid
graph TD
    subgraph "NPM Workspace Monorepo"
        Client["Frontend (React + Vite)"]
        Server["Backend (Express + Node.js)"]
        Shared["Shared (Zod Schemas)"]
    end
    
    Client <-->|Checks rules via| Shared
    Server <-->|Checks rules via| Shared
    
    Client <-->|REST API & SSE| Server
    
    subgraph "Outside Stuff"
        MongoDB[(MongoDB Atlas)]
        Groq["Groq API (Llama 3.3 70B)"]
    end
    
    Server <-->|Mongoose| MongoDB
    Server <-->|REST| Groq
```

## Why a Monorepo?

The best part of this setup is the `@resume-engine/shared` package. It holds all the Zod schemas. 
- The React forms use these schemas to stop users from submitting bad data.
- The Express routes use the exact same schemas to check incoming requests before saving anything to the database.
- It means I only write the validation rules once.

## What's Running Where

### Frontend
- **Framework**: React 19 and Vite.
- **Styling**: Tailwind CSS v4. It also uses Framer Motion for some smooth animations and Radix UI for accessible components (like modals and dropdowns).
- **State**: Zustand keeps track of the user's login state and profile data without the headache of Redux.
- **PDF Previews**: When the server generates a PDF, the frontend grabs the blob and shows it in an `iframe`. It feels instant.

### Backend
- **Framework**: Node.js running Express 5.1.0.
- **Database**: MongoDB using Mongoose.
- **AI Brain**: Groq SDK talking to the `llama-3.3-70b-versatile` model.
- **Security**: The usual suspects—Helmet for headers, rate limiters to stop spam, and BCrypt for passwords.
- **PDF Maker**: Puppeteer. It runs as a singleton (just one instance of Chrome that stays open) so it doesn't crash the server.

### Where it's Hosted
- **Frontend**: Vercel.
- **Backend**: An AWS EC2 instance running NGINX as a reverse proxy, managed by PM2.
- **Database**: MongoDB Atlas.

## How a Request Actually Works

### Example 1: Updating your Profile
1. The React app sends a `PUT /api/profile` request.
2. The server catches it. First, it goes through basic security (Helmet, rate limits, checking for weird Mongo injection strings).
3. The auth middleware checks the HttpOnly cookie to see who the user is.
4. The Zod middleware checks the request body against the shared schema to make sure the data looks right.
5. The controller saves it to MongoDB.
6. The server sends back a success message.

### Example 2: The AI Engine Doing Its Thing
1. You hit the "Tailor" button, sending a `POST /api/tailor` request with the Job Description.
2. The server opens a Server-Sent Events (SSE) connection so it can stream data back.
3. The backend grabs your Master Profile, strips out your personal info (name, email, etc.), and builds a massive prompt.
4. It sends this to Groq and starts streaming status updates back to your browser (like "Evaluating fit...").
5. The AI follows the strict rules I set up.
6. When the AI is done, the backend parses the JSON, saves it to the database, and streams the final result to the frontend.
7. The connection closes.

### Example 3: Creating the PDF
1. You click download. The client sends the finalized text to `POST /api/resume/generate`.
2. The backend shoves that text into an HTML template using Handlebars.
3. The running Puppeteer instance takes that HTML and turns it into a PDF buffer.
4. The server sends the buffer back as a downloadable file.
