# Database Schema

I'm using MongoDB with Mongoose. Here's a quick look at the main collections and what they actually hold.

## The `User` Collection
This handles login details, subscriptions, and usage tracking.

- `email`: String (Unique)
- `password`: String (Hashed, you can't query this by default)
- `role`: Enum `["user"]` (Defaults to user)
- `subscription`:
  - `plan`: Enum `["free", "pro"]`
  - `status`: Enum `["active", "inactive"]`
  - `dailyTailorLimit`: Number
  - `usage`: Tracks how many times they've used the AI today (`count`), how many PDFs they've made, and the last time they used it.
- `isVerified`: Boolean (for email verification)
- `otp`, `resetPasswordToken`: Strings (also hidden from normal queries)

**How it works**:
- Whenever a password is saved or changed, a Mongoose hook automatically hashes it using `bcrypt` before it hits the database.
- There's a helper method to compare plain-text passwords during login.

## The `Profile` Collection
This is where the user's Master Profile lives.

- `user`: ObjectId (Links back to the User collection)
- `fullName`, `email`, `phoneNumber`, `linkedinUsername`, etc.: Strings
- `professionalSummary`: String
- `experience`: An array of objects (job title, company, dates, and the bullet points)
- `education`: An array of objects (school, degree, grade, etc.)
- `skills`: An array of objects grouped by category
- `projects`: An array of objects (name, tech stack, link, bullet points)

**How it works**:
- The schema makes sure a User ID can only be attached to one Profile. You can't have duplicate profiles.

## The `TailoredResume` Collection
This stores the output after the AI is done rewriting things.

- `user`: ObjectId
- `jobDescription`: String (the raw text pasted by the user)
- `jobDescriptionHash`: String (a SHA-256 hash of the JD so we know if they paste the exact same job twice)
- `tailoredResponse`: Object (the raw JSON payload the AI sent back)
- `score`: Number
- `jobTitle`, `companyName`: Strings

**How it works**:
- Indexed by user and date so the history page loads fast.
- Indexed by the JD hash so we can warn users before they waste a credit on a job they already tailored.

## Making Sure Things Don't Break (Transactions)
When you sign up, the backend runs a Mongoose Transaction. It creates your `User` record and an empty `Profile` record at the exact same time. If the database crashes in the middle of it, the whole thing cancels. This stops weird bugs where you manage to create an account but the app crashes when you try to load your missing profile.
