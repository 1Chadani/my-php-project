
# Agile Readiness Tool — Full App

## Setup
1) Create MySQL DB `agile_readiness` and import your SQL (the dump you shared).
2) Copy this folder to your web root, e.g. `AgileReadiness_`.
3) Ensure `.env` is correct (DB creds, keys, APP_URL).
4) Visit `http://localhost/AgileReadiness_/public/?route=home`.

## Roles
- Log in as admin: use your existing admin user from DB (e.g., `admin@example.com` with the password from DB).

## Features Included
- Auth (login/register/logout), CSRF, sessions
- Tests: list, start, save per-question, submit
- Baseline scoring + DeepSeek AI scoring (stored in `ai_results`)
- Results page with sections + AI summary; cohort average
- AI Coaching Chat tied to attempt (`deepseek_chats`)
- Courses: list, course view, chapter player, progress mark (`course_progress`)
- Admin analytics + CSV exports

## Notes
- This code expects the schema present in your dump (tables like `tests`, `sections`, `questions`, `options`, `assessment_runs`, `answers`, `ai_results`, `deepseek_chats`, `courses`, `chapters`, `chapter_videos`, `course_channels`, `course_playlists`, `course_progress`).
- If YouTube/DeepSeek API keys are invalid or rate-limited, pages still render; AI scoring will fallback to baseline summary.
