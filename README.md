# 🛡️ Attention Guardian AI

**Turn Online Distractions into Learning Opportunities.**

![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-5-000000?logo=express)
![Chrome](https://img.shields.io/badge/Chrome-Extension-4285F4?logo=googlechrome&logoColor=white)
![Manifest](https://img.shields.io/badge/Manifest-V3-orange)
![Generative AI](https://img.shields.io/badge/Generative_AI-OpenRouter-purple)
![Status](https://img.shields.io/badge/Status-Functional-brightgreen)

---

## 📖 About the Project

**Attention Guardian AI** is a Generative AI-powered productivity Chrome extension designed to improve the online learning experience by converting distracting advertisements into meaningful micro-learning opportunities.

Unlike traditional ad blockers that simply hide advertisements, Attention Guardian AI identifies supported advertisement elements and replaces them with context-aware educational study tips.

During YouTube video advertisements, the extension displays interactive Data Structures and Algorithms (DSA) quizzes, allowing users to practise programming concepts while waiting for their videos.

The project also includes a React-based analytics dashboard that tracks study cards, advertisement replacements, recently detected learning topics and generated educational content.

### 🎯 Problem Statement

Students and developers frequently use online educational platforms to learn programming, develop technical skills and prepare for interviews. However, advertisements often interrupt their concentration and learning experience.

Attention Guardian AI aims to transform these interruptions into productive learning moments through contextual AI-generated content.

---

## ✨ Key Features

### 🚫 Intelligent Advertisement Replacement

- Detects supported advertisement elements using JavaScript DOM selectors.
- Replaces selected advertisement containers with educational study cards.
- Monitors dynamically loaded advertisements using MutationObserver.
- Supports dynamic YouTube page navigation.

### 🧠 Context-Aware AI Study Tips

- Identifies programming topics from webpage titles and URLs.
- Detects concepts using webpage text and keyword matching.
- Generates short, relevant educational tips using Generative AI.
- Supports topics such as JavaScript, React, HTML, CSS, Python, Java, SQL and DSA.

### 🎯 Interactive YouTube Quizzes

- Detects YouTube video advertisements.
- Displays interactive DSA multiple-choice quizzes over the video player.
- Provides four answer options.
- Highlights correct and incorrect selections.
- Displays an explanation after answering.
- Requests additional quizzes approximately every 15 seconds during longer advertisements.
- Includes logic to remove the quiz overlay when the advertisement ends.

### 📴 Offline Quiz Fallback

- Includes a predefined bank of 10 DSA questions.
- Uses offline questions when the AI quiz request fails or does not return a question.
- Provides educational content even when the AI service is temporarily unavailable.

### 📊 React Analytics Dashboard

- Daily advertisement replacement count.
- Total study cards displayed.
- Most frequently detected learning topic.
- Topic-wise visual statistics.
- Recent study tips.
- Searchable study cards.
- Case-insensitive search.
- Dark and light themes.

### 💾 Local Data Storage

- Stores learning statistics using the Chrome Storage API.
- Retains the 10 most recent study tips.
- Resets the daily advertisement counter on the first recorded replacement of a new day.
- Saves dashboard theme preferences using LocalStorage.
- Does not require an external database.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| JavaScript (ES6+) | Core application logic |
| HTML5 | Webpage and study card structure |
| CSS3 | Styling and layouts |
| Chrome Extension API | Browser extension functionality |
| Manifest V3 | Extension configuration and permissions |
| DOM API | Advertisement detection and webpage manipulation |
| MutationObserver | Monitoring dynamic webpage changes |
| Node.js | Backend JavaScript runtime |
| Express.js | REST API development |
| OpenRouter API | Accessing external AI models |
| Large Language Models | Generating study tips and quizzes |
| React.js | Analytics dashboard |
| React Router DOM | Dashboard navigation |
| Chrome Storage API | Persistent learning statistics |
| LocalStorage | Theme preference storage |
| node-fetch | Backend HTTP requests |
| dotenv | Environment variable management |
| CORS | Cross-origin API communication |
| Git & GitHub | Version control |

### 🤖 AI Model Configuration

The original project used:

```text
openai/gpt-4o-mini
```

For free local demonstrations, the backend can use:

```text
openrouter/free
```

This router automatically selects an available free AI model through OpenRouter.

The application uses existing Large Language Models through an API. It does not train or fine-tune its own AI model.

Free model availability, response times and request limits depend on OpenRouter and its model providers.

---

## 🧩 System Architecture

The project follows a client-server architecture with three primary application components:

1. Chrome Extension
2. Node.js AI Backend
3. React Analytics Dashboard

```mermaid
flowchart TD
    A[User Browses Website] --> B[Chrome Extension]
    B --> C[Advertisement Detection]
    C --> D[Topic and Concept Detection]
    D --> E[Node.js and Express Backend]
    E --> F[OpenRouter API]
    F --> G[Large Language Model]
    G --> H[AI Study Tip or Quiz]
    H --> E
    E --> I[Extension Renders Educational Content]
    I --> J[Chrome Storage]
    J --> K[Content Script Message Bridge]
    K --> L[React Analytics Dashboard]
```

### 📡 Component Responsibilities

| Component | Responsibility |
|---|---|
| Chrome Extension | Detects advertisements, identifies topics and renders educational content |
| Node.js Backend | Handles API requests and constructs AI prompts |
| OpenRouter | Routes requests to external AI models |
| AI Model | Generates educational tips and quizzes |
| Chrome Storage | Stores study tip history and usage statistics |
| React Dashboard | Displays learning analytics and saved study cards |

---

## ⚙️ How It Works

### 1. Study Tip Workflow

```mermaid
flowchart TD
    A[Open Supported Website] --> B[Content Script Executes]
    B --> C[Scan DOM for Advertisements]
    C --> D[Detect Topic and Concept]
    D --> E[Request Study Tip from Backend]
    E --> F[OpenRouter AI API]
    F --> G[Return Generated Tip]
    G --> H[Replace Advertisement with Study Card]
    H --> I[Update Chrome Storage]
    I --> J[Display Statistics in Dashboard]
```

The extension identifies advertisement containers using website-specific DOM selectors.

It extracts programming-related keywords from the page title, URL and webpage text to determine the current topic and concept.

The detected topic and concept are sent to the local Express backend, which constructs a prompt and requests a short educational tip from the AI model.

The generated tip is then displayed inside the selected advertisement container.

### 2. YouTube Quiz Workflow

```mermaid
flowchart TD
    A[YouTube Video Advertisement] --> B[Detect Advertisement]
    B --> C[Request DSA Quiz]
    C --> D{AI Question Available?}
    D -->|Yes| E[Use AI Generated Quiz]
    D -->|No| F[Use Offline Quiz Bank]
    E --> G[Display Interactive Quiz Overlay]
    F --> G
    G --> H[User Selects Answer]
    H --> I[Show Answer Feedback]
    I --> J[Display Explanation]
    J --> K[Remove Overlay When Ad Ends]
```

The quiz overlay covers the video player while the advertisement continues playing. It does not skip the advertisement or block the underlying video network request.

### 3. Dashboard Data Flow

```mermaid
flowchart LR
    A[Study Cards Displayed] --> B[Chrome Storage]
    B --> C[Content Script]
    C --> D[window.postMessage]
    D --> E[React Dashboard]
    E --> F[Statistics and Study Cards]
```

The dashboard communicates with the extension through a content-script message bridge using `window.postMessage()`.

---

## 🌐 Supported Websites

| Website | Feature | Status |
|---|---|---|
| YouTube | Advertisement study cards | ✅ Implemented and tested |
| YouTube | Video advertisement quiz overlay | ✅ Implemented and tested |
| W3Schools | Contextual study cards | ✅ Implemented and tested |
| GeeksforGeeks | Advertisement study cards | ✅ Implemented |
| Javatpoint | Content script configuration | 🚧 Advertisement replacement pending |

### Note

Advertisement detection depends on the HTML structure of each website. Website updates may require updating the corresponding DOM selectors.

The extension replaces supported advertisement elements and does not guarantee removal of every advertisement.

---

## 📦 Project Structure

```text
AttentionGuardian-AI/
│
├── extension/
│   ├── content.js
│   ├── background.js
│   ├── manifest.json
│   ├── style.css
│   └── icons/
│       ├── icon16.png
│       ├── icon48.png
│       └── icon128.png
│
├── dashboard/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Stats.jsx
│   │   │   ├── Topics.jsx
│   │   │   └── RecentTips.jsx
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── StudyCards.jsx
│   │   │   └── Settings.jsx
│   │   ├── services/
│   │   │   └── extensionData.js
│   │   ├── App.js
│   │   ├── App.css
│   │   └── index.js
│   ├── package.json
│   └── package-lock.json
│
├── server.js
├── package.json
├── package-lock.json
├── .gitignore
├── .env                  # Created locally; do not commit
└── README.md
```

### 📂 Important Files

| File | Description |
|---|---|
| `extension/content.js` | Main extension logic, advertisement detection, AI requests, quiz overlay and storage |
| `extension/manifest.json` | Chrome Extension Manifest V3 configuration |
| `extension/background.js` | Earlier background API implementation; not registered in the current manifest |
| `extension/style.css` | Additional stylesheet included in the project |
| `server.js` | Express backend, AI prompts and OpenRouter API integration |
| `.env` | Stores the OpenRouter API key |
| `dashboard/src/App.js` | Dashboard routing, layout and theme management |
| `dashboard/src/components/Stats.jsx` | Learning statistics and recent tips |
| `dashboard/src/pages/StudyCards.jsx` | Saved study cards and search functionality |
| `dashboard/src/pages/Settings.jsx` | Placeholder for future extension preferences |
| `dashboard/src/services/extensionData.js` | Communication between React and the Chrome extension |

---

# 🚀 Installation Guide

Follow the steps in the given order to run Attention Guardian AI on your laptop.

The commands below are written for Windows PowerShell, including the integrated terminal in Visual Studio Code.

---

## 1️⃣ Prerequisites

Install the following software before starting:

| Software | Download |
|---|---|
| Node.js and npm | [Download Node.js](https://nodejs.org/) |
| Google Chrome | [Download Chrome](https://www.google.com/chrome/) |
| Visual Studio Code | [Download VS Code](https://code.visualstudio.com/) |
| Git | [Download Git](https://git-scm.com/downloads) |

An internet connection is required for installing dependencies and generating AI content.

### Verify Installation

Open PowerShell or Command Prompt and execute:

```powershell
node -v
npm -v
git --version
```

The project has been successfully tested on Windows with:

```text
Node.js: v24.16.0
npm: 11.13.0
Git: 2.54.0.windows.1
```

These are tested versions, not mandatory exact versions.

---

## 2️⃣ Clone the GitHub Repository

Open PowerShell in the directory where you want to store the project.

For example, to clone the project into your Windows user directory, execute:

```powershell
cd "$HOME"
git clone https://github.com/SaiKarthik29/AttentionGuardian-AI.git
cd AttentionGuardian-AI
```

Your current terminal location should now look similar to:

```text
PS C:\Users\YourName\AttentionGuardian-AI>
```

### Open the Project in VS Code

From the project root, execute:

```powershell
code .
```

If the `code` command is unavailable, open VS Code manually and select:

```text
File → Open Folder → AttentionGuardian-AI
```

### Alternative: Download as ZIP

If Git is not installed:

1. Open the GitHub repository.
2. Click **Code**.
3. Select **Download ZIP**.
4. Extract the ZIP file.
5. Open the extracted project folder in VS Code.

### Verify the Correct Project Directory

The folder opened in VS Code must directly contain:

```text
AttentionGuardian-AI/
├── dashboard/
├── extension/
├── server.js
├── package.json
└── README.md
```

If your project is inside another folder, navigate into the actual project root before running npm commands.

For example:

```powershell
cd "D:\attention guardian ai\AttentionGuardian-AI"
```

Use your own project location if it is different.

---

## 3️⃣ Install Backend Dependencies

In VS Code, open:

```text
Terminal → New Terminal
```

Make sure the terminal is located in the **project root**, where `server.js` and the backend `package.json` are present.

Example:

```text
PS D:\attention guardian ai\AttentionGuardian-AI>
```

Run:

```powershell
npm install
```

This installs the backend dependencies:

- Express
- CORS
- dotenv
- node-fetch

After installation, the root folder will contain a new `node_modules` directory.

```text
AttentionGuardian-AI/
├── node_modules/
├── dashboard/
├── extension/
├── server.js
└── package.json
```

npm may display dependency deprecation warnings or security audit warnings.

If the installation completes successfully, these warnings do not necessarily prevent local development. Review security vulnerabilities separately before production deployment.

Do not blindly execute `npm audit fix --force`, as it may introduce breaking changes.

---

## 4️⃣ Create an OpenRouter API Key

The application requires an OpenRouter API key to generate AI-powered study tips and quizzes.

### Create the API Key

1. Visit [OpenRouter](https://openrouter.ai/).
2. Create an account or sign in.
3. Open the [API Keys page](https://openrouter.ai/settings/keys).
4. Click **Create Key**.
5. Enter the following configuration:

| Field | Suggested Value |
|---|---|
| Name | AttentionGuardian-AI |
| Tags | Optional |
| Expiration | Choose your preferred expiry |
| Credit Limit | Custom amount — $0 for free-model testing |
| Reset Limit | N/A |

6. Click **Create**.
7. Copy the generated API key and store it securely.

A $0 credit-limit key successfully worked during local testing with the free-model router. Provider policies and limits may change.

### Important

- API key creation does not automatically provide free access to every AI model.
- Use a free AI model for zero-cost requests.
- Free models may have daily request limits.
- Never share or publish your actual API key.
- A key without an expiration remains valid until revoked.

---

## 5️⃣ Configure the Environment File

Create a file named `.env` in the **project root directory**, not inside `dashboard` or `extension`.

Correct location:

```text
AttentionGuardian-AI/
├── .env
├── server.js
├── package.json
├── dashboard/
└── extension/
```

Open `.env` and add:

```env
OPENROUTER_KEY=your_openrouter_api_key_here
```

Replace `your_openrouter_api_key_here` with your generated OpenRouter API key.

Save the file.

The backend reads this key using the `dotenv` package.

```javascript
const OPENROUTER_KEY = process.env.OPENROUTER_KEY;
```

The `.env` file must remain local and must not be committed to GitHub.

---

## 6️⃣ Configure a Free AI Model

**File location:**

```text
AttentionGuardian-AI/server.js
```

If your downloaded version already uses `openrouter/free` with the token limits below, skip this step.

Older versions of the project use GPT-4o-mini, which may require paid API credits.

Open `server.js` and search for:

```javascript
model: "openai/gpt-4o-mini",
```

Replace both occurrences with:

```javascript
model: "openrouter/free",
```

### Configure Study Tip Generation

Inside the `/tip` endpoint, configure the request body as follows:

```javascript
body: JSON.stringify({
  model: "openrouter/free",
  messages: [{ role: "user", content: prompt }],
  max_tokens: 1024
})
```

### Configure Quiz Generation

Inside the `/quiz` endpoint, configure the request body as follows:

```javascript
body: JSON.stringify({
  model: "openrouter/free",
  messages: [{ role: "user", content: prompt }],
  max_tokens: 2048,
  temperature: 0.9
})
```

### Why Are Higher Token Limits Required?

Some free AI models use reasoning tokens before generating their final response.

The original token limits of 40 and 180 may be insufficient for reasoning-enabled models, resulting in empty responses.

The increased limits give the model more room to complete the request.

The study tip prompt still instructs the AI to produce a short educational sentence rather than a long explanation.

Save `server.js` after making these changes.

---

## 7️⃣ Start the Backend Server

Open a terminal in VS Code.

Make sure the terminal is in the project root:

```text
PS D:\attention guardian ai\AttentionGuardian-AI>
```

Run:

```powershell
npm start
```

Expected terminal output:

```text
> attentionguardian-ai@1.0.0 start
> node server.js

AI server running on http://localhost:5000
```

The backend is now running on:

```text
http://localhost:5000
```

**Keep this terminal running throughout your session.**

Do not close the terminal or stop the server while using AI-powered extension features.

---

## 8️⃣ Test the Backend APIs

Before installing the Chrome extension, verify that both AI endpoints are working.

### Test the Study Tip API

Open Google Chrome and enter:

```text
http://localhost:5000/tip?topic=javascript&concept=loop
```

Example response:

```json
{
  "tip": "Check your loop condition before each iteration to prevent errors."
}
```

The generated tip may vary between requests.

If the response is always:

```json
{
  "tip": "Practice coding consistently."
}
```

check the backend terminal. This is the application's fallback response and does not confirm successful AI generation.

### Test the Quiz API

Open another Chrome tab and enter:

```text
http://localhost:5000/quiz
```

Example response:

```json
{
  "question": "Which data structure follows FIFO?",
  "options": [
    "Stack",
    "Queue",
    "Tree",
    "Graph"
  ],
  "answerIndex": 1,
  "explanation": "Queue follows First In First Out."
}
```

If both endpoints return meaningful content, the backend AI integration is working for those requests.

---

## 9️⃣ Install the Chrome Extension

Keep the backend server running.

1. Open Google Chrome.
2. Enter the following address:

```text
chrome://extensions/
```

3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Navigate to the project directory.
6. Select only the `extension` folder.

Example folder location:

```text
D:\attention guardian ai\AttentionGuardian-AI\extension
```

Do not select the entire project folder or the dashboard folder.

The selected folder must directly contain:

```text
extension/
├── manifest.json
├── content.js
├── background.js
├── style.css
└── icons/
```

After loading the extension, Chrome should display:

```text
Attention Guardian 1.0
Replaces distracting ads with AI educational content.
```

Make sure the extension is enabled.

You can also pin the extension to the Chrome toolbar.

---

## 🔟 Test the Extension

### Test on W3Schools

Open:

[https://www.w3schools.com/react/default.asp](https://www.w3schools.com/react/default.asp)

When a supported advertisement element is detected, a study card should appear.

Example:

```text
Study Tip

Always use a unique, stable key prop for list items.
```

### Test on GeeksforGeeks

Open:

[https://www.geeksforgeeks.org/](https://www.geeksforgeeks.org/)

Navigate to a programming tutorial and look for study cards in supported advertisement containers.

### Test on YouTube

Open:

[https://www.youtube.com/](https://www.youtube.com/)

The extension may replace supported homepage advertisements with educational study tips.

Play a video containing an advertisement. During a detected advertisement, an interactive quiz overlay should appear.

Example:

```text
Quick DSA Quiz

What is the time complexity of Binary Search?

A. O(n)
B. O(log n)
C. O(n²)
D. O(1)
```

Select an answer to view feedback and an explanation.

### Note

An advertisement must be present and detectable for the relevant replacement or overlay to appear.

If the website was already open before installing the extension, refresh the webpage.

---

## 1️⃣1️⃣ Install React Dashboard Dependencies

The React dashboard is a separate application with its own `package.json` and dependencies.

Do not stop the backend server.

In VS Code, open a **second terminal** by clicking the `+` icon in the terminal panel.

Navigate to the dashboard directory.

If your terminal is currently in the project root, execute:

```powershell
cd dashboard
```

Alternatively, use the complete path:

```powershell
cd "D:\attention guardian ai\AttentionGuardian-AI\dashboard"
```

Replace the example path with your actual project location.

Your terminal should now look similar to:

```text
PS D:\attention guardian ai\AttentionGuardian-AI\dashboard>
```

Run:

```powershell
npm install
```

This installs React, React DOM, React Router DOM, react-scripts and the dashboard's other dependencies.

The dashboard has its own `node_modules` directory.

---

## 1️⃣2️⃣ Start the React Dashboard

In the same dashboard terminal, execute:

```powershell
npm start
```

Expected output:

```text
> dashboard@0.1.0 start
> react-scripts start

Starting the development server...
```

The dashboard should open at:

```text
http://localhost:3000
```

Compilation warnings may appear due to older development dependencies or unused variables. If webpack completes compilation, the dashboard can still run.

### ⚠️ Important: Use the Same Chrome Profile

The dashboard must be opened in the **same Google Chrome profile where the Attention Guardian extension is installed**.

Chrome Storage is isolated between browser profiles.

For example, if the extension is installed in your personal Chrome profile but the dashboard opens in your work profile, the dashboard may display:

```text
Ads Replaced Today: 0
Total Study Cards Seen: 0
No topics yet
No tips yet
```

To resolve this, open:

```text
http://localhost:3000
```

in the Chrome profile containing the installed extension.

---

## 🖥️ Final Running Environment

Both terminals should remain running.

| Terminal | Working Directory | Command | Port |
|---|---|---|---|
| Terminal 1 | `AttentionGuardian-AI/` | `npm start` | 5000 |
| Terminal 2 | `AttentionGuardian-AI/dashboard/` | `npm start` | 3000 |

```text
VS Code
│
├── Terminal 1
│   └── Node.js Backend
│       http://localhost:5000
│
└── Terminal 2
    └── React Dashboard
        http://localhost:3000
```

The Chrome extension runs inside the browser and does not require a separate terminal.

---

## 🔄 How to Run the Project Again

After completing the initial installation, you do not need to reinstall dependencies every time.

### Terminal 1 — Backend

```powershell
cd "D:\attention guardian ai\AttentionGuardian-AI"
npm start
```

### Terminal 2 — Dashboard

```powershell
cd "D:\attention guardian ai\AttentionGuardian-AI\dashboard"
npm start
```

Use your actual project path in both commands.

Open Chrome using the profile containing the extension.

The extension will continue to work as long as it remains installed and enabled, with the backend running for AI generation.

To stop either server, press `Ctrl + C` in its corresponding terminal.

---

# 📊 Dashboard Features

## Dashboard Page

The main dashboard displays:

- Advertisements replaced today.
- Total study cards displayed.
- Most frequently detected topic.
- Topic-wise learning statistics.
- Recent study tips.

URL:

```text
http://localhost:3000/
```

## Study Cards Page

Displays the 10 most recently stored educational tips in a searchable grid.

The search functionality is case-insensitive.

For example, searching for `select` returns study cards containing `SELECT`.

URL:

```text
http://localhost:3000/study
```

## Theme Switching

The dashboard supports:

- 🌙 Dark Mode
- ☀️ Light Mode

The selected theme is stored locally and reused when the dashboard is reopened.

## Settings Page

URL:

```text
http://localhost:3000/settings
```

Currently, this page is a placeholder for future extension preferences.

---

# 📡 REST API Documentation

**Base URL:**

```text
http://localhost:5000
```

| Method | Endpoint | Description |
|---|---|---|
| GET | `/tip` | Generates a contextual study tip |
| GET | `/quiz` | Generates a DSA multiple-choice question |

## GET /tip

Generates a short educational tip based on the provided topic and concept.

### Query Parameters

| Parameter | Description | Example |
|---|---|---|
| `topic` | Programming subject | javascript |
| `concept` | Specific programming concept; optional | loop |

### Example Request

```http
GET /tip?topic=javascript&concept=loop
```

### Example Response

```json
{
  "tip": "Use meaningful variable names to improve code readability."
}
```

## GET /quiz

Generates a random DSA multiple-choice question.

### Example Request

```http
GET /quiz
```

### Example Response

```json
{
  "question": "Which data structure uses LIFO?",
  "options": [
    "Queue",
    "Stack",
    "Tree",
    "Graph"
  ],
  "answerIndex": 1,
  "explanation": "Stack follows Last In First Out."
}
```

The `answerIndex` value uses zero-based indexing.

The current backend selects quiz topics randomly. The extension sends topic and difficulty parameters, but the backend does not yet use those parameters to control question generation.

---

# 💾 Data Storage

Attention Guardian AI does not use MongoDB, MySQL or any other external database.

Learning statistics are stored locally using:

```javascript
chrome.storage.local
```

### Storage Keys

| Key | Purpose |
|---|---|
| `ag_stats` | Advertisement count, study card count and topic statistics |
| `ag_recentTips` | Latest 10 study tips |
| `ag_lastReset` | Date used to reset the daily advertisement counter |
| `ag_theme` | Dashboard theme preference, stored using LocalStorage |

### Example Stored Statistics

```json
{
  "ag_stats": {
    "adsBlockedToday": 17,
    "cardsSeen": 17,
    "topics": {
      "html": 4,
      "react": 4,
      "javascript": 2
    }
  }
}
```

The above values are illustrative.

The application tracks displayed educational cards and detected topics, rather than measuring actual learning mastery.

---

# 🔒 Privacy and Security

Attention Guardian AI is designed with local-first data storage.

- Learning statistics are stored within the user's Chrome profile.
- No external database is required.
- No user account or registration is required by the application.
- The OpenRouter API key is stored in a local `.env` file.
- The active extension processes webpage content locally for topic and concept detection.
- The detected topic and concept are sent to the backend and external AI provider as part of the study tip prompt.
- Quiz prompts are generated by the backend.

### Local Backend vs Cloud AI

Although the Node.js backend runs locally, AI inference is performed by external models accessed through OpenRouter.

Therefore:

- The application is not completely offline.
- Internet access is required for AI-generated content.
- AI requests are subject to the external provider's privacy and usage policies.
- Predefined offline quizzes can be displayed when AI quiz generation is unavailable.

The current implementation is intended for local development and demonstrations.

Additional security hardening, including API response validation, safe rendering of AI-generated content, message-bridge restrictions and backend access controls, is recommended before public deployment.

---

# 🔧 Troubleshooting Guide

## Issue 1: Node.js or npm Is Not Recognized

Example:

```text
node is not recognized as an internal or external command
```

**Solution:**

Install Node.js, restart the terminal and verify:

```powershell
node -v
npm -v
```

---

## Issue 2: npm Cannot Find package.json

Example:

```text
npm error ENOENT
Could not read package.json
```

**Reason:**

The terminal is located in the wrong directory.

**Solution:**

For backend installation:

```powershell
cd "D:\attention guardian ai\AttentionGuardian-AI"
npm install
```

For dashboard installation:

```powershell
cd "D:\attention guardian ai\AttentionGuardian-AI\dashboard"
npm install
```

Use the actual location of your extracted or cloned project.

---

## Issue 3: Invalid or Expired API Key

**Symptoms:**

- AI-generated content is unavailable.
- The study tip endpoint repeatedly returns a generic fallback.
- The quiz endpoint returns an empty JSON object.

**Solution:**

1. Verify your key in OpenRouter.
2. Generate a new key if necessary.
3. Update the root `.env` file.
4. Restart the backend.

---

## Issue 4: AI Tip Always Shows the Same Generic Message

Example:

```json
{
  "tip": "Practice coding consistently."
}
```

**Possible reason:**

The AI model may have consumed its output token allowance during reasoning without generating a final response.

Check the backend terminal for:

```text
finish_reason: length
content: null
```

**Solution:**

Ensure that `server.js` uses:

```javascript
model: "openrouter/free",
max_tokens: 1024
```

inside the `/tip` endpoint.

Restart the backend and test the API again.

Also check for invalid API keys, free-model availability and request limits.

---

## Issue 5: Quiz API Returns an Empty Object

Example:

```json
{}
```

**Possible reasons:**

- AI model did not return usable content.
- Output token limit was reached.
- AI response did not contain valid JSON.
- Free API rate limit was reached.
- AI provider is temporarily unavailable.

**Solution:**

Ensure that the `/quiz` request uses:

```javascript
max_tokens: 2048,
temperature: 0.9
```

For debugging, locate the following code inside the `/quiz` endpoint:

```javascript
const data = await response.json();
```

Add these lines immediately below it:

```javascript
console.log("QUIZ HTTP STATUS:", response.status);
console.log("QUIZ AI RAW:", JSON.stringify(data));
```

Restart the backend and test the quiz endpoint again.

These logs help identify the upstream response and actual cause of the failure.

Use detailed AI response logging only during development.

---

## Issue 6: Extension Does Not Load

**Possible reason:**

The incorrect folder was selected in Chrome.

**Solution:**

Go to:

```text
chrome://extensions/
```

Enable Developer mode and select **Load unpacked**.

Select:

```text
AttentionGuardian-AI/extension/
```

The selected folder must contain `manifest.json`.

---

## Issue 7: Study Cards Do Not Appear

Check the following:

- Backend is running on port 5000.
- Extension is installed and enabled.
- Website is supported.
- A compatible advertisement element is present.
- The webpage has been refreshed after installing the extension.
- The AI API is accessible.

Website layout changes may also affect advertisement detection.

---

## Issue 8: Dashboard Displays Zero Statistics

**Possible reason:**

The dashboard is opened in a different Chrome profile.

**Solution:**

Open:

```text
http://localhost:3000
```

in the same Chrome profile where the extension is installed and being used.

Generate study cards on a supported website, then refresh the dashboard.

The dashboard reads stored statistics when its components load; it is not a continuously updating live analytics service.

---

## Issue 9: npm Displays Deprecation or Audit Warnings

Some dependencies may generate warnings during installation or application startup.

Review the warnings using:

```powershell
npm audit
```

Run this command separately in the backend and dashboard directories.

Avoid executing:

```powershell
npm audit fix --force
```

without reviewing the proposed dependency changes.

The current project contains legacy development dependencies that should be updated and tested before production deployment.

---

## Issue 10: Code Changes Are Not Reflected

### Backend Changes

Stop the backend using `Ctrl + C` and restart it:

```powershell
npm start
```

### Extension Changes

Go to:

```text
chrome://extensions/
```

Click the reload icon on the Attention Guardian extension, then refresh the supported website.

### Dashboard Changes

The React development server normally recompiles when source files are saved.

If necessary, restart the dashboard from its directory using:

```powershell
npm start
```

---

# 🎯 Use Cases

Attention Guardian AI can be useful for:

- Students learning programming languages.
- Software developers revising technical concepts.
- Candidates preparing for coding interviews.
- DSA and algorithm practice.
- Self-paced online learning.
- Productivity-focused educational browsing.
- Contextual micro-learning.
- Demonstrating Generative AI integration in browser extensions.

---

# 📌 Current Limitations

- Advertisement detection is based on website-specific DOM selectors.
- Not every advertisement is guaranteed to be replaced.
- Topic and concept detection use rule-based keyword matching.
- AI-generated responses may occasionally be inaccurate or incomplete.
- Free AI models have availability and usage limitations.
- The dashboard stores only the latest 10 study tips.
- Quiz difficulty control is not fully integrated with the backend.
- Persistent quiz performance tracking is not yet implemented.
- Javatpoint advertisement replacement is pending.
- The Settings page is currently a placeholder.
- The backend and dashboard must be started locally.
- Dependency updates and security hardening are required before production deployment.

---

# 🚀 Future Enhancements

- [ ] Publish the extension to the Chrome Web Store.
- [ ] Deploy the AI backend securely to the cloud.
- [ ] Support additional educational websites.
- [ ] Complete Javatpoint integration.
- [ ] Improve advertisement detection reliability.
- [ ] Add personalized learning recommendations.
- [ ] Add selectable quiz topics and difficulty levels.
- [ ] Track quiz scores and answer accuracy.
- [ ] Introduce learning streaks and achievements.
- [ ] Add bookmarks for favourite study tips.
- [ ] Implement extension preferences.
- [ ] Improve AI response validation and fallback handling.
- [ ] Optimize AI response latency and token usage.
- [ ] Add comprehensive automated tests.
- [ ] Improve privacy and security controls.
- [ ] Explore local LLM integration for offline AI generation.

---

# ✅ Project Status

| Component | Status |
|---|---|
| Node.js Backend | ✅ Working |
| Express REST APIs | ✅ Working |
| OpenRouter Integration | ✅ Working |
| Free AI Model Integration | ✅ Tested |
| Contextual Study Tips | ✅ Working |
| Chrome Extension | ✅ Working |
| W3Schools Study Cards | ✅ Tested |
| YouTube Study Cards | ✅ Tested |
| YouTube Quiz Overlay | ✅ Tested |
| Incorrect Answer Feedback | ✅ Tested |
| React Analytics Dashboard | ✅ Working |
| Chrome Storage Integration | ✅ Working |
| Study Card Search | ✅ Tested |
| Dark and Light Themes | ✅ Tested |
| Production Deployment | 🚧 Planned |
| Security Hardening | 🚧 Planned |

The application has been successfully restored and manually tested on a separate Windows laptop.

The core features are functional for local usage, educational demonstrations and portfolio presentations.

---

# 👨‍💻 Author

**Sai Karthik Sriram**

GitHub: [@SaiKarthik29](https://github.com/SaiKarthik29)

Project Repository: [AttentionGuardian-AI](https://github.com/SaiKarthik29/AttentionGuardian-AI)

---

# 🙏 Acknowledgements

- Google Chrome Extension APIs
- OpenRouter
- Node.js
- Express.js
- React.js
- The open-source developer community

---

# ⭐ Support the Project

If you find this project interesting or useful:

- Give the repository a ⭐ on GitHub.
- Share it with students and developers.
- Suggest improvements through GitHub Issues.
- Contribute new features and enhancements.

---

**🛡️ Attention Guardian AI — Less Distraction. More Learning.**
