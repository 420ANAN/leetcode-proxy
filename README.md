LeetCode: Stats Visualizer

A modern web application built with HTML, CSS, JavaScript, and Node.js that allows users to enter their 
LeetCode username, fetch their coding statistics via the LeetCode GraphQL API, and visualize the results
dynamically through interactive charts and counters.

🚀 Features
🎯 Frontend (HTML, CSS, JavaScript)

User-friendly interface for entering LeetCode username

Responsive dashboard with real-time data visualization

Dynamic charts (using Chart.js or similar) displaying:

Problem-solving distribution (Easy / Medium / Hard)

Submissions trend over time

Animated counters showing:

Total problems solved

Global ranking

Acceptance rate

Error handling for invalid usernames or failed requests

Dark / Light mode toggle for better UX

⚙️ Backend (Node.js + Express + CORS Proxy)

Simple Node.js backend acting as a proxy to handle LeetCode GraphQL requests

CORS Anywhere setup to bypass cross-origin restrictions

Securely fetches user stats and serves them to frontend

Can be run locally or deployed online (Render / Vercel / Replit)

🗂️ Project Structure
LeetMatric/
│
├── index.html              # Main frontend page
├── style.css               # Styling and layout
├── script.js               # Frontend logic and chart rendering
│
├── server.js               # Node.js backend proxy server
│
├── package.json            # Node dependencies and scripts
└── README.md               # Project documentation

💡 How It Works

The user enters their LeetCode username in the input box.

The frontend sends a fetch request to the Node.js backend.

The backend uses a CORS proxy to securely query LeetCode’s GraphQL API.

The data returned includes solved problems, ranking, and submission stats.

The frontend dynamically updates:

Charts (using Chart.js)

Counters (animated with JS)

User information panel

🧰 Technologies Used
Category	Technologies
Frontend	HTML5, CSS3, JavaScript (ES6)
Backend	Node.js, Express.js, cors-anywhere
API	LeetCode GraphQL API
Deployment	Localhost / Render / Vercel (optional)

⚙️ Installation and Setup
🪜 1. Clone the Repository
git clone https://github.com/your-username/LeetMatric.git
cd LeetMatric

🪜 2. Install Dependencies
npm install

🪜 3. Run the Backend Proxy
node server.js


You’ll see:

CORS Anywhere proxy running on 0.0.0.0:8080

🪜 4. Open the Frontend

Simply open index.html in your browser:

file:///path/to/LeetMatric/index.html


Or use a simple local server (recommended):

npx live-server

📊 Example Output

✅ User Info:

Username: johndoe

Total Problems Solved: 562

Ranking: #34,210

Acceptance Rate: 74%

📈 Charts Shown:

Pie Chart: Easy / Medium / Hard Problems Solved

Bar Chart: Recent Submission Activity

🧩 Troubleshooting
Issue	Possible Cause	Fix
403 Forbidden	CORS proxy blocked	Make sure your Node.js proxy (server.js) is running
No data found	Invalid username	Check if the entered username exists on LeetCode
Cannot find module	Missing dependencies	Run npm install again
Graph not loading	Chart.js not loaded	Ensure the <script> for Chart.js is added in index.html
🌐 Optional: Deploying Online

You can deploy the proxy and frontend to make it accessible from anywhere.
Recommended platforms:

Frontend: Vercel / Netlify

Backend: Render / Railway / Replit

🧑‍💻 Author

Anand Kumar
🎓 BBA Student | 💻 Aspiring Developer | 🚀 Passionate about Full Stack and AI Integration

🪪 License

This project is licensed under the MIT License — feel free to use and modify it.
