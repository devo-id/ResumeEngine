# Auth Flow

Authentication in this app is handled using JSON Web Tokens (JWT). I wanted to make sure it was secure, so I avoided storing tokens in `localStorage` where scripts could grab them.

## Getting In (AuthN)

### 1. Signing Up
1. You enter your email and a password.
2. The backend (`/api/auth/register`) opens a Mongoose transaction. It creates a `User` record and an empty `Profile` record at the exact same time. If one fails, they both fail.
3. Before saving to the database, it hashes the password with `bcrypt`.
4. The server generates a JWT containing your user ID.
5. It drops that token into an `HttpOnly`, `Secure` cookie and sends it to your browser.
6. You're logged in immediately.

### 2. Logging In & Staying Logged In
- When you hit `/login`, it just verifies the password and sets a new `HttpOnly` cookie.
- Every time you open the app (in `App.tsx`), Zustand runs a `validateToken()` function by pinging `/api/auth/me`. 
- The backend checks for the cookie. It specifically ignores authorization headers so tokens can't leak that way. It decodes the JWT and finds your user record.
- If everything checks out, the frontend loads the app.

### 3. Logging Out
- Hitting `/api/auth/logout` tells the server to clear the cookie. 
- The frontend throws away the user data from Zustand.

## Permissions (AuthZ)

### 1. User Roles
- Everyone is a `"user"` by default.

### 2. Handling Limits and Subscriptions
- When you try to use the AI to tailor a resume, the backend checks your `dailyTailorLimit` to make sure you haven't run out of credits.
- Whenever you load the app, the `/api/auth/me` route checks if your subscription is still active. If your time is up, it automatically bumps you back down to the free tier.
