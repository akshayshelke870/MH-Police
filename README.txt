MH POLICE QUIZ COMMAND

Run:
1. Extract the ZIP file.
2. Open index.html in a modern browser (Chrome recommended).
3. Register with your name, 10-digit Indian mobile number, password, Maharashtra, and district.
4. Later, log in with the same mobile number and password.

Login / registration:
- Maharashtra is the only state option.
- All 36 Maharashtra districts are available in the district selector.
- Mobile number is used as the account ID; duplicate registrations are blocked on this browser.
- Passwords are stored as salted PBKDF2-SHA256 hashes, not as plain text.
- Each registered mobile number has a separate quiz progress record.
- Account and quiz data are currently stored in this browser/device using localStorage.

IMPORTANT LIMITATION:
This is a front-end/local-device login prototype. It does NOT create a central online account. The same account will not automatically work on another phone/computer, and clearing browser storage can erase accounts and progress. A production website needs a server-side authentication API and database (with server-side password hashing, HTTPS, rate limiting, and account recovery). Do not use this local prototype to store sensitive personal information.

Scoring:
- Correct answer: +5 tokens
- Wrong answer: -2 tokens
- Each quiz: 10 questions
- Correctly answered questions are permanently mastered and are not asked again.
- Missed questions return in later quizzes in small batches (1 to 3), alongside new questions.

JSON format:
[
  {"id": 1, "question": "Question text", "options": ["A", "B", "C", "D"], "answer": "B"}
]
The answer must exactly match one of the options. Marathi UTF-8 JSON is supported.

The initial Marathi GK question bank is embedded in app.js. Rank thresholds are editable near the top of app.js in the RANKS array. The leaderboard remains local to this browser/device; a shared online leaderboard requires a backend/database.


ADMIN JSON UPLOAD ACCESS
Only a successful login using the configured admin mobile number and password reveals the Question Management / JSON upload section.
IMPORTANT SECURITY LIMITATION: This is a static HTML/CSS/JavaScript website. The admin gate is client-side and credentials can be discovered by someone who inspects the JavaScript. Do not use this as production security. For real protection, move authentication and admin authorization to a server (for example Firebase Authentication + Firestore/Storage security rules).
