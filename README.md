# Hugging AI — Flask Chatbot

A browser-based chatbot prototype built with Flask, vanilla JavaScript and the Hugging Face Inference API. The backend sends chat prompts to the configured Mistral-7B-Instruct endpoint and returns the generated response to the web interface.

> **Status:** Learning project. Review the setup and security notes below before running or deploying it.

## Features
- Flask application with a browser-based chat interface
- Hugging Face Inference API integration
- Conversation history passed with chat requests
- Input length and conversation-history validation
- Flask-Limiter request limits
- Configurable API key through an environment variable
- Basic security response headers and application logging

## Technology
| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript |
| Model service | Hugging Face Inference API |
| HTTP client | requests |
| Rate limiting | Flask-Limiter |
| Cross-origin configuration | Flask-CORS |

## Requirements
- Python 3.8+
- pip
- Hugging Face access token with permission to use the selected inference service
- Network access to the Hugging Face API

## Setup
```bash
git clone https://github.com/mdxsuhail/hugging-Ai-bot.git
cd hugging-Ai-bot
python -m venv venv
```

Windows PowerShell:
```powershell
.\venv\Scripts\Activate.ps1
```

macOS / Linux:
```bash
source venv/bin/activate
```

Install dependencies:
```bash
pip install -r requirements.txt
```

Set the API token in the terminal session. Do not commit the token to Git:
```powershell
$env:HUGGING_FACE_API_KEY = "your_token_here"
```

macOS / Linux:
```bash
export HUGGING_FACE_API_KEY="your_token_here"
```

Start the Flask application:
```bash
python app.py
```

The Flask development server is configured to use port 5000. Open http://127.0.0.1:5000.

## Request flow
1. The user submits a message in the browser.
2. The frontend sends a JSON request to the Flask /chat route.
3. Flask validates the message and conversation history.
4. The backend sends the request to the configured Hugging Face model endpoint.
5. The response is returned to the browser for display.

## API routes
| Method | Route | Purpose |
|---|---|---|
| GET | / | Serve the chat page |
| GET | /health | Basic health response |
| POST | /chat | Validate and process a chat request |

## Configuration and security notes
- HUGGING_FACE_API_KEY is required when the Flask module starts.
- SECRET_KEY can be supplied as an environment variable; use a strong, stable value outside local development.
- Flask-Limiter uses in-memory storage, so limits are not shared across multiple application instances and reset when the process restarts.
- The current input checks use pattern matching; they are not a complete security boundary.
- Treat this as a development prototype, not a production-hardened service.

**Setup issue to check:** app.py calls render_template("index.html"), while the repository listing places index.html at the repository root. Flask normally looks for templates inside a templates/ directory. Move the file to templates/index.html or update the route before expecting the home page to render.

## Repository contents
- app.py — Flask routes, Hugging Face request handling and configuration
- index.html — chat page markup
- static/ — frontend assets
- requirements.txt — Python dependencies
- SECURITY.md — security reporting information

## Future improvements
- Fix and test the template path and startup flow.
- Add automated tests for request validation and API failures.
- Use a production WSGI server and shared rate-limit storage for deployment.
- Review CSP and CORS policies against the actual deployment origin.
- Add clearer API error states and model availability handling.

**Author:** Mohammed Suhail · ECE student
