ANIRBAN ROY - CREATIVE DEVELOPER PORTFOLIO
==========================================

PROJECT OVERVIEW
----------------
This is a responsive personal portfolio website built with Python and Flask,
HTML, CSS, and JavaScript. It uses a futuristic visual style with subtle
animations, hover effects, a responsive navigation menu, and a contact form.

The main page is organized into these sections:
1. About
2. Experience
3. Education
4. Skills
5. Projects
6. Contact

PROJECT FILES
-------------
app.py
    Flask application. Serves the portfolio page and handles the contact form
    API request.

requirements.txt
    Python packages required by the project.

templates/index.html
    Page structure and portfolio content.

static/css/style.css
    Colors, layout, responsive styles, hover effects, and animations.

static/js/main.js
    Interactive effects, mobile navigation, scroll reveals, and contact form
    submission.

README.txt
    Project information and instructions for installing and running the site.

REQUIREMENTS
------------
- Python 3.9 or newer
- pip
- A modern web browser

INSTALLATION AND RUNNING
------------------------
1. Open PowerShell or a terminal.

2. Change to the project folder. For example:

   cd "C:\Users\ANIRBAN ROY\OneDrive\Desktop\portfolio"

3. Install the required Python package:

   python -m pip install -r requirements.txt

4. Start the Flask development server:

   python app.py

5. Open this address in your browser:

   http://127.0.0.1:5000

To stop the server, return to the terminal and press Ctrl+C.

If the "python" command is not recognized on Windows, try using "py" instead:

   py -m pip install -r requirements.txt
   py app.py

CUSTOMIZING THE PORTFOLIO
-------------------------
- Update your introduction and About section in templates/index.html.
- Replace the Experience and Education placeholder text with your own history.
- Edit the skill names and technologies in the Skills section.
- Replace the sample project names, descriptions, artwork, and "#" links in the
  Projects section with your actual projects.
- Update the social links in the introductory section with your profile URLs.
- Adjust the colors, typography, spacing, and responsive styles in
  static/css/style.css.
- Edit interactive behavior in static/js/main.js.

CONTACT FORM NOTE
-----------------
The form sends its fields to the Flask endpoint at /api/contact. The current
endpoint checks that the fields are filled in and returns a confirmation
response, but it does not save messages or send email. Add a storage or email
service before using it to receive real contact submissions.

The Google Fonts stylesheet is loaded from Google Fonts, so the selected fonts
require an internet connection. The site uses system fallbacks if they cannot
be loaded.
