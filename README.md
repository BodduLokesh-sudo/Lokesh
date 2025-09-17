# PhishCheck AI

PhishCheck AI is a web-based application designed to help users identify and protect themselves from phishing emails. By leveraging a simple and intuitive interface, users can paste email content and receive an instant risk analysis.

## ✨ Core Features

-   **Email Content Scanner:** Paste the full content of a suspicious email into the text area.
-   **Risk Analysis:** The application provides a clear, color-coded risk assessment (Safe, Suspicious, High Risk).
-   **Detailed Reporting:** Shows which specific keywords and links were flagged as suspicious.
-   **Modern UI:** A clean, responsive, and user-friendly interface built with Bootstrap.

## 🛠️ Tech Stack

-   **Frontend:** React, TypeScript, Bootstrap
-   **Backend:** Node.js, Express, TypeScript
-   **Deployment:** Vercel

## 🚀 Running Locally

To run this project on your local machine, you will need to run the client and the server in two separate terminals.

**1. Run the Backend Server:**

```bash
# Navigate to the server directory
cd phishing-detector/server

# Install dependencies
npm install

# Start the server (runs on http://localhost:3001)
npm start
