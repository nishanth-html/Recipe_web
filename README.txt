RecipeMate Free — no API key required
======================================

This version uses a built-in local recipe library and runs without an AI API key,
account, or paid API subscription. It gives different recipes different ingredient
lists and cooking instructions. Cooking-style selections adjust the recipe guidance.

RUN IN VS CODE (Windows)
1. Extract this ZIP.
2. Open the extracted RecipeMate_Free folder in VS Code.
3. Select Terminal > New Terminal.
4. Run: npm install
5. Run: npm start
6. Open http://localhost:3000 in Chrome.

You can also double-click start.bat after extracting. It installs dependencies
on the first run and starts the website.

NO .env FILE IS NEEDED.
NO API KEY IS NEEDED.

FILES
- public/index.html : Page structure and recipe form
- public/style.css  : Website design and responsive layout
- public/app.js     : Local recipe database, search and cooking-style logic
- server.js         : Small local web server
- package.json      : Express dependency and start command

IMPORTANT
This is a rule-based local recipe library, not a live generative AI service.
It works offline after the first npm install (the Google Fonts are optional).
Only recipes included in its database have fully specific instructions. If a dish
is not in the library, the site offers a clearly labelled general starter template.
