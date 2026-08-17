# The LLM Pipeline

The main feature of ResumeEngine is how it takes your Master Profile and a Job Description and uses AI to rewrite your resume. Here is how that pipeline actually works behind the scenes.

## Step by Step

### 1. Getting the Data & Hiding Your Info
When you click "Tailor", the backend grabs your Master Profile from the database. 
I built it so it never sends your contact info (like your name, email, phone number, or LinkedIn) to the AI. It only packs up your work experience, skills, and projects. 

### 2. Building the Prompt
Next, the backend puts together a massive text block. It includes:
- The Job Description you pasted.
- Your sanitized profile data.
- A huge set of rules (the system prompt) that tells the AI exactly how to behave. This forces the AI to act like a strict hiring manager instead of a hype man.

### 3. Talking to Groq
The server fires this prompt off to the Groq API (using the `llama-3.3-70b-versatile` model). It specifically asks the AI to return the answer as a structured JSON object.
- **Fail-safes**: I wrapped this API call in a "circuit breaker". If Groq goes down or gets super slow, the app catches it quickly and shows an error instead of just hanging forever.
- **Live Updates**: While the AI is thinking, the server uses Server-Sent Events (SSE) to push little status updates to the frontend, like "Evaluating fit..."

### 4. Processing the Result
Once the AI finishes and sends back the JSON:
- The backend checks it to make sure the AI actually followed the JSON rules.
- If the AI decided you are a decent fit for the job (a "Yes" verdict), the backend saves all the rewritten bullets and suggestions to the database.
- It then stitches this new AI-written content together with your real contact info so it's ready to be turned into a PDF.
- Finally, it sends the whole package back to your browser so you can see it.

## Stopping the AI from Making Stuff Up

The biggest problem with using AI for resumes is that it lies. The prompt I wrote fixes this using a few rules:
- **Checking Dates**: It looks at the current date to see if you have weird gaps or super short jobs.
- **Being Mean**: It defaults to giving low scores. A 100% match basically doesn't exist.
- **Fact Checking**: If your summary says you're an "Expert in React", but you don't mention React in any of your past jobs, the AI will call you out on it.
- **Cutting the Fluff**: If you apply for a Software Engineering job and list your high school job at a coffee shop, the AI will just tell you to delete it instead of trying to make it sound relevant.
