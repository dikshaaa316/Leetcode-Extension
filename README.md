 # DSA Extension - AI Assistant for LeetCode

This repository contains the source code for a Chrome extension that provides AI-powered hints for LeetCode problems.

## Project Structure

This project is a monorepo containing two main parts:

* `/frontend`: The Chrome extension itself, built with vanilla HTML, CSS, and JavaScript.
* `/backend`: The Node.js and TypeScript server that connects to an AI service to generate hints.

## Getting Started

### Prerequisites

* [Node.js](https://nodejs.org/) (v18 or later recommended)
* A Groq API Key (or OpenAI, if you modify the server)

### 1. Backend Setup

The backend server receives data from the extension and communicates with the AI.

```bash
# Navigate to the backend directory
cd backend

# Install dependencies
npm install

# Create a .env file and add your API key
# OPENAI_API_KEY="YOUR_API_KEY_HERE"
echo "GROQ_API_KEY='YOUR_GROQ_API_KEY_HERE'" > .env

# Start the server
npm run dev
```
The server will be running at `http://localhost:3001`.

### 2. Frontend Setup

The frontend is the Chrome extension that runs in the user's browser.

1.  Open Google Chrome.
2.  Navigate to `chrome://extensions`.
3.  Turn on **"Developer mode"** in the top-right corner.
4.  Click **"Load unpacked"**.
5.  Select the `frontend` folder from this project.

The extension should now be loaded and will be active on LeetCode problem pages.