# 🛡️ Attention Guardian AI

### Turn Online Distractions into Learning Opportunities

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?logo=express)
![Chrome](https://img.shields.io/badge/Chrome-Extension-4285F4?logo=googlechrome&logoColor=white)
![AI](https://img.shields.io/badge/AI-OpenRouter-purple)
![Status](https://img.shields.io/badge/Status-Working-brightgreen)

---

## 📖 About the Project

**Attention Guardian AI** is an AI-powered productivity Chrome extension that replaces distracting advertisements on supported learning websites with contextual study tips and interactive quizzes.

Instead of simply blocking advertisements, it transforms online distractions into meaningful micro-learning opportunities, helping students stay productive while browsing educational content.

The project also includes a React-based analytics dashboard to track learning statistics and revisit previously generated study tips.

---

## ✨ Features

- 🚫 Replaces supported advertisements with educational study cards.
- 🧠 Generates context-aware study tips using Generative AI.
- 🎯 Displays interactive DSA quizzes during YouTube advertisements.
- ✅ Provides answer feedback and explanations.
- 📴 Includes offline quizzes when AI generation is unavailable.
- 📊 React dashboard with learning statistics.
- 🔍 Searchable recent study cards.
- 🌙 Dark and light theme support.
- 💾 Local browser-based data storage.
- 🆓 Supports free AI models through OpenRouter.

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Programming Language | JavaScript |
| Browser Extension | Chrome Extension API — Manifest V3 |
| Frontend | React.js, HTML, CSS |
| Backend | Node.js, Express.js |
| AI Integration | OpenRouter API |
| AI Model | OpenRouter Free Model Router |
| Data Storage | Chrome Storage API, LocalStorage |
| Navigation | React Router DOM |
| Advertisement Detection | DOM API, MutationObserver |
| Version Control | Git & GitHub |

---

## 🧩 Architecture

```mermaid
flowchart TD
    A[Chrome Extension] --> B[Ad and Topic Detection]
    B --> C[Node.js and Express Backend]
    C --> D[OpenRouter AI API]
    D --> E[AI Generated Tips or Quizzes]
    E --> F[Render Educational Content]
    F --> G[Chrome Storage]
    G --> H[React Analytics Dashboard]
```

### How It Works

1. The Chrome extension detects supported advertisements.
2. It identifies the topic and concept of the webpage.
3. The local backend sends a prompt to OpenRouter.
4. The AI model generates a study tip or quiz.
5. The extension displays educational content on the webpage.
6. Learning statistics are saved locally and displayed in the React dashboard.

---

## 🌐 Supported Websites

| Website | Functionality |
|---|---|
| YouTube | Study tips and interactive quiz overlays |
| W3Schools | Contextual study tips |
| GeeksforGeeks | Contextual study tips |
| Javatpoint | Integration planned |

Advertisement replacement depends on the website's HTML structure and supported advertisement elements.

---

## 📂 Project Structure

```text
AttentionGuardian-AI/
│
├── extension/
│   ├── content.js
│   ├── background.js
│   ├── manifest.json
│   ├── style.css
│   └── icons/
│
├── dashboard/
│   ├── public/
│   ├── src/
│   └── package.json
│
├── server.js
├── package.json
├── package-lock.json
├── .gitignore
├── .env                  # Create locally
└── README.md
```

---

# 🚀 Installation & Setup

Follow the steps below in order to run the project locally.

## 1️⃣ Prerequisites

Make sure the following software is installed:

- [Node.js and npm](https://nodejs.org/)
- [Google Chrome](https://www.google.com/chrome/)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Git](https://git-scm.com/downloads)

Verify the installation using PowerShell or Command Prompt:

```bash
node -v
npm -v
git --version
```

An internet connection is required for dependency installation and AI generation.

---

## 2️⃣ Clone the Repository

Open a terminal in your preferred directory and run:

```bash
git clone https://github.com/SaiKarthik29/AttentionGuardian-AI.git
cd AttentionGuardian-AI
```

Open the project in VS Code:

```bash
code .
```

Alternatively, download the repository as a ZIP file, extract it and open the extracted `AttentionGuardian-AI` folder in VS Code.

**Current terminal path should look like:**

```text
PS D:\YourFolder\AttentionGuardian-AI>
```

All commands below use example paths. Replace `D:\YourFolder` with your actual project location.

---

## 3️⃣ Install Backend Dependencies

Open a terminal in VS Code.

Make sure you are inside the **root project folder**, containing `server.js` and `package.json`.

```text
PS D:\YourFolder\AttentionGuardian-AI>
```

Run:

```bash
npm install
```

---

## 4️⃣ Configure the OpenRouter API Key

1. Visit [OpenRouter API Keys](https://openrouter.ai/settings/keys).
2. Sign in or create an account.
3. Click **Create Key**.
4. Enter a name such as `AttentionGuardian-AI`.
5. Configure your preferred expiration.
6. Set a custom credit limit of `$0` for free-model testing.
7. Create and copy your API key.

Create a `.env` file inside the **root project directory**.

```text
AttentionGuardian-AI/
├── .env
├── server.js
└── package.json
```

Add the following line:

```env
OPENROUTER_KEY=your_openrouter_api_key_here
```

Replace the placeholder with your actual API key.

> ⚠️ Never share your API key or commit the `.env` file to GitHub.

---

## 5️⃣ Configure the Free AI Model

Open `server.js` in the root project folder.

Ensure that both the `/tip` and `/quiz` endpoints use:

```javascript
model: "openrouter/free",
```

Recommended output token limits:

| Endpoint | Configuration |
|---|---|
| `/tip` | `max_tokens: 1024` |
| `/quiz` | `max_tokens: 2048` |

These limits accommodate reasoning-enabled free AI models.

If these configurations are already present, no changes are required.

Free model availability and request limits depend on OpenRouter.

---

## 6️⃣ Start the Backend Server

**Terminal 1 — Project root**

```text
PS D:\YourFolder\AttentionGuardian-AI>
```

Run:

```bash
npm start
```

Expected output:

```text
AI server running on http://localhost:5000
```

Test the APIs in your browser:

- **Study Tip:** [http://localhost:5000/tip?topic=javascript&concept=loop](http://localhost:5000/tip?topic=javascript&concept=loop)
- **Quiz:** [http://localhost:5000/quiz](http://localhost:5000/quiz)

Both endpoints should return educational content in JSON format.

> Keep this terminal running while using the extension.

---

## 7️⃣ Install the Chrome Extension

1. Open Google Chrome.
2. Navigate to `chrome://extensions/`.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the `extension` folder.

**Example folder path:**

```text
D:\YourFolder\AttentionGuardian-AI\extension
```

Make sure the selected folder contains `manifest.json`.

The **Attention Guardian** extension should now appear in Chrome.

Pin the extension to the browser toolbar if desired.

---

## 8️⃣ Test the Extension

Open any supported website:

- [W3Schools](https://www.w3schools.com/react/default.asp)
- [GeeksforGeeks](https://www.geeksforgeeks.org/)
- [YouTube](https://www.youtube.com/)

When a supported advertisement is detected, the extension displays a study card.

**Example:**

```text
Study Tip

Always use a unique, stable key prop for list items.
```

During YouTube video advertisements, an interactive DSA quiz overlay appears.

Select an answer to view feedback and an explanation.

If the website was already open before installing the extension, refresh the page.

---

## 9️⃣ Run the React Dashboard

Keep the backend server running and open a **second terminal** in VS Code.

Navigate to the dashboard folder:

```powershell
cd "D:\YourFolder\AttentionGuardian-AI\dashboard"
```

Your terminal should now look like:

```text
PS D:\YourFolder\AttentionGuardian-AI\dashboard>
```

Install the dashboard dependencies:

```bash
npm install
```

Start the React application:

```bash
npm start
```

Open the dashboard:

👉 [http://localhost:3000](http://localhost:3000)

> ⚠️ Open the dashboard in the same Chrome profile where the Attention Guardian extension is installed. Otherwise, learning statistics may display zero values.

---

## 🖥️ Running the Project

Both terminals must remain running for the complete application experience.

| Terminal | Directory | Command | Port |
|---|---|---|---|
| Terminal 1 | `AttentionGuardian-AI/` | `npm start` | 5000 |
| Terminal 2 | `AttentionGuardian-AI/dashboard/` | `npm start` | 3000 |

After the initial setup, there is no need to run `npm install` every time.

Simply start both servers from their respective directories and ensure the Chrome extension is enabled.

---

## 📊 Dashboard

The React dashboard provides:

- Advertisements replaced today.
- Total study cards displayed.
- Most frequently detected topic.
- Topic-wise learning statistics.
- Recent 10 study tips.
- Case-insensitive study card search.
- Dark and light themes.

All learning statistics are stored locally using the Chrome Storage API.

No external database is required.

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/tip?topic=javascript&concept=loop` | Generate a contextual study tip |
| GET | `/quiz` | Generate a DSA multiple-choice question |

**Base URL:** `http://localhost:5000`

---

## 🔧 Quick Troubleshooting

| Issue | Solution |
|---|---|
| npm cannot find `package.json` | Verify the current terminal directory |
| API key expired | Generate a new key and update `.env` |
| Generic study tip or empty quiz | Check API key, model availability, token limits and backend logs |
| Extension does not load | Select the `extension` folder containing `manifest.json` |
| Study cards do not appear | Verify the backend is running and refresh the supported website |
| Dashboard shows zero statistics | Open it in the same Chrome profile as the extension |
| npm deprecation warnings | Review dependencies; avoid blindly running `npm audit fix --force` |

Restart the backend after changing `server.js` or `.env`.

Reload the extension from `chrome://extensions/` after modifying extension files.

---

## 🔒 Privacy & Security

- Learning statistics are stored locally in Chrome.
- Webpage topic and concept detection happens locally.
- Only the detected topic, concept and generated prompts are sent to the external AI service.
- API keys are stored using environment variables.
- No external database or application user registration is required.

The backend runs locally, while AI generation is performed through OpenRouter's cloud-based AI models.

---

## 🎯 Use Cases

- Students learning programming.
- Coding interview preparation.
- DSA practice.
- Technical concept revision.
- Productivity-focused browsing.
- Micro-learning reinforcement.

---

## 🚀 Future Enhancements

- [ ] Publish to Chrome Web Store.
- [ ] Deploy the backend securely to the cloud.
- [ ] Support additional educational websites.
- [ ] Personalized learning recommendations.
- [ ] Quiz difficulty selection.
- [ ] Quiz scores and performance tracking.
- [ ] Gamified quizzes and learning streaks.
- [ ] Fully offline AI generation.
- [ ] Improved security and automated testing.

---

## ✅ Project Status

- ✔ Chrome extension functional.
- ✔ AI study tip generation tested.
- ✔ AI quiz overlay tested.
- ✔ React dashboard functional.
- ✔ Local storage integration working.
- ✔ Study card search and theme switching tested.
- ✔ Successfully tested on a separate Windows laptop.

Currently intended for local usage, educational demonstrations and portfolio presentations. Production deployment and further security hardening are planned.

---

## 👨‍💻 Author

**Sai Karthik Sriram**

[![GitHub](https://img.shields.io/badge/GitHub-SaiKarthik29-181717?logo=github)](https://github.com/SaiKarthik29)

---

## ⭐ Support

If you find this project useful, give it a ⭐ on GitHub and share it with others.

---

**🛡️ Attention Guardian AI — Less Distraction. More Learning.**
