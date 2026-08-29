# Counter App

A simple Flask app that uses sessions to track how many times a user has visited the home page.

## Run it
pip install flask
python app.py

Then open http://localhost:5000 in your browser.

## How it works
The root route (/) checks if a `visits` key exists in the session, and if not, starts it at 0. Every time the page loads, the counter increases by 1 and gets displayed on the page.

Visiting /destroy_session clears the session and redirects back to the home page, resetting the counter.
