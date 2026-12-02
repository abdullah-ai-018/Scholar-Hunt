# Scholar Hunt

Scholar Hunt is a scholarship research and application workspace. It brings together a retrieval-augmented chatbot, résumé scoring, and tools for tracking deadlines and preparing application materials.

## Explore the repository

- [chatbot.py](chatbot.py) and [scholarships/](scholarships/) cover the retrieval workflow and scholarship material.
- [ats.py](ats.py) and [cv_templates/](cv_templates/) cover résumé scoring and CV templates.
- [scholarship_tracker.py](scholarship_tracker.py), [deadline_calendar.py](deadline_calendar.py), and [checklist_generator.py](checklist_generator.py) support application planning.
- [app.py](app.py) is the application entry point. Python dependencies are listed in [requirements.txt](requirements.txt).

The retrieval workflow uses LangChain. The web application is built with Flask.
