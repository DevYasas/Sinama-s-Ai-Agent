# Sinama's AI

Sinama's AI is a responsive, Sri Lanka-inspired AI agent concept. It presents a polished
landing page and an interactive front-end chat preview for exploring questions, shaping
drafts, and planning next steps.

## Preview

Open [`web.html`](web.html) directly in a browser.

The demo can also be served locally:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000/web.html`.

## Features

- Responsive desktop and mobile layout
- Sinhala, Tamil, and English welcome text
- Capabilities and workflow sections
- Interactive chat preview with suggested prompts
- Enter-to-send and Shift+Enter line-break behavior
- New-conversation reset control
- Reduced-motion accessibility support
- No external dependencies

## Project Structure

- `web.html` - Complete page, styles, and front-end chat behavior
- `README.md` - Project documentation

## Important

This project is a front-end concept only. It does not call an AI provider or backend.
Messages remain in the browser, and the assistant response is a fixed demonstration
message.

To turn this into a working AI agent, connect the chat form to a backend or AI API and
keep credentials on the server rather than in the browser.

## Browser Support

The page uses standard HTML, CSS, and JavaScript and works in modern browsers.
