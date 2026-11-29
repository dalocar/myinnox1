# OMNI Coach for maintainer review

OMNI Coach is a read-only dashboard for reviewing workout history from a local
MyInnoX1 installation. This snapshot uses the same MyInnoX1 revision as the
working installation (`160dc78`). The coach is a single page at
[`static/coach.html`](static/coach.html), provided for review before deciding
how to integrate it upstream.

## Try it locally

1. Start the MyInnoX1 service from this checkout with
   `docker compose run --build --rm -p 127.0.0.1:8787:8787 innodigym-editor`.
2. Open <http://localhost:8787/> and sign into MyInnoX1. In the same browser,
   open <http://localhost:8787/coach.html>.
3. Choose a 30, 90 or 180 day history window and select **Analyse my workouts**.
   The page shows recent sessions, training frequency, exercise trends and
   coaching observations.
4. **Download coach report** saves JSON locally. **Copy AI review prompt**
   copies the existing review prompt and report so you can paste them into an
   AI chat yourself. Supply any goals or training preferences in that chat.

The dashboard uses the existing MyInnoX1 login and workout endpoints. It makes
no direct request to an AI service and does not change workouts or programs.
Reports and copied prompts can contain the workouts of whoever runs the app.

## Known limitations

- The record list requests up to 200 workouts. Use a shorter range if you hit
  that limit. Failed detail requests can also make the analysis incomplete.
- Sets are ranked using recorded weight × reps. The dashboard does not
  normalize dual cable setups or distinguish resistance modes, and it cannot
  reliably identify warm-ups or missing manual sessions.
- Assisted pull-ups are flagged for manual comparison. Lower assistance at
  equal reps is stronger performance. The ranking formula does not account for
  that on its own.
- The original page is in English. Clipboard access depends on the browser.
  The JSON download remains available if clipboard access is denied.
