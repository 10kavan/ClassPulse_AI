# ClassPulse AI

An early-warning and auto-intervention system for at-risk students, built as an AI Automation internship project on n8n — aligned with UN SDG 4 (Quality Education).

## What it does
- Ingests student attendance, grades, and quiz scores from Google Sheets
- Computes a weighted risk score and routes students into LOW / MEDIUM / HIGH tiers
- MEDIUM risk → AI (Gemini) generates a personalized micro-lesson, delivered via Telegram
- HIGH risk → AI generates a teacher briefing + translated parent alert, both delivered instantly
- All outcomes feed back into a risk-history sheet, closing the loop

## Team
Kavangun Kaur (Team Leader), Raghav Goyal, Ishita, Nikhil, Jatin

## Live workflow
https://kitoo.app.n8n.cloud/workflow/j1b4LXrxvFXm0ded
