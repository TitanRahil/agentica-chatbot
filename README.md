# Embeddable AI Chatbot System

A production-ready, framework-free AI chatbot widget powered by Google Gemini and FastAPI.

## Project Structure

```
embeddable-ai-chatbot/
├── backend/              # FastAPI Python Backend
│   ├── main.py           # Application Logic
│   ├── requirements.txt  # Python Dependencies
│   └── .env              # API Keys (Not committed)
└── widget/               # Frontend Widget
    ├── widget.js         # The Magic Script
    └── index.html        # Demo Page
```

## 1. Backend Setup

The backend handles the AI communication securely.

### Prerequisites
- Python 3.8+
- Google Gemini API Key

### Installation

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Create a `.env` file with your API key:
   ```env
   GEMINI_API_KEY=your_api_key_here
   ```

### Running the Server

Start the server using Uvicorn:

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```
(Or use `python -m uvicorn main:app ...` if uvicorn is not in PATH)

The API will be available at `http://localhost:8000`.

## 2. Frontend Widget

The widget is a single Javascript file that can be dropped into any website.

### Integration

Add the following to your HTML (before the closing `</body>` tag):

```html
<!-- 1. Configure the Widget -->
<script>
    window.ChatWidgetConfig = {
        apiUrl: "http://localhost:8000/chat", // Your Backend URL
        botName: "My AI Assistant",
        themeColor: "#4F46E5",
        welcomeMessage: "Hello! How can I help you?"
    };
</script>

<!-- 2. Load the Script -->
<script src="path/to/widget.js"></script>
```

### Features

- **Framework Independent**: Pure Vanilla JS.
- **Shadow DOM**: Styles are isolated and won't conflict with your site.
- **Responsive**: Works on desktop and mobile.
- **Configurable**: Customize colors, names, and endpoints easily.

## 3. Demo

1. Start the backend as described above.
2. Open `widget/index.html` in your browser.
3. Chat with the bot!
