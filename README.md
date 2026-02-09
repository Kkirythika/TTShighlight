Synchronized Text Highlighting with Text-to-Speech (TTS):

Project Overview:

This project is a React-based frontend application that synchronizes Text-to-Speech (TTS) audio playback with real-time text highlighting.
As the text is spoken aloud, the corresponding word is highlighted in the user interface.

The application is designed to improve content comprehension for users with low literacy or visual impairments and is well-suited for rural knowledge dissemination platforms such as Vikaspedia.

Features:

Browser-native Text-to-Speech using Web Speech API

Synchronized word-level text highlighting

Play, Pause, Resume, and Stop controls

Adjustable speech rate

Multiple Indian language support

Clean and responsive UI built using Material UI (MUI)

Supported Languages:

Subject to browser voice availability

English (en-IN)

Hindi (hi-IN)

Tamil (ta-IN)

Telugu (te-IN)

Gujarati (gu-IN)

Marathi (mr-IN)

If a selected language voice is not available in the browser, the application gracefully falls back to an available voice to ensure uninterrupted Text-to-Speech playback.

Text Highlighting Behavior:

English (en-IN) and Hindi (hi-IN) use the native onboundary event provided by the Web Speech API for accurate word-level highlighting.

Tamil (ta-IN) uses a timing-based word highlighting approach, which works reliably without boundary event support.

Other Indian languages use timing-based highlighting when boundary events are not available.

Technology Stack:

React (Hooks-based)

Material UI (MUI)

Web Speech API

Setup and Installation:

1. Install Node.js

Download and install the LTS version:
https://nodejs.org

Verify installation:

node -v
npm -v

2. Install VS Code

Open the project folder in VS Code.

Recommended extensions:

ES7+ React/Redux Snippets

Prettier

Material UI Snippets

3. Clone the Repository
git clone <https://github.com/Kkirythika/TTShighlight.git>
cd tts-vikass

4. Install Dependencies
npm install

5. Run the Application
npm start


The application opens at:
http://localhost:3000

Test TTS playback and synchronized text highlighting.

Browser Compatibility

Tested on:

Google Chrome 

Microsoft Edge 

Opera 

Mozilla Firefox  (limited Web Speech API support)

Safari (macOS / iOS only)

Note: Safari is not supported on Windows.

Known Limitations:

Availability of the onboundary event depends on the browser and OS-specific Text-to-Speech engine.

English (en-IN) and Hindi (hi-IN) synchronized word-level highlighting works reliably in supported browsers.

Tamil (ta-IN) text highlighting works correctly using a timing-based approach.

Support for Telugu, Gujarati, and Marathi depends on browser voice availability.

Some Indian language voices do not emit boundary events, which limits precise word-level highlighting.

For languages without boundary event support, timing-based highlighting is approximate.

Voice quality, speech rate behavior, and highlighting accuracy may vary across browsers and operating systems.

Mozilla Firefox has limited Web Speech API support, which may affect TTS behavior.

