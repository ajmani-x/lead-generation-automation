# Lead Generation & Automated Lead Routing System

## Overview
This project demonstrates a simple lead generation workflow that captures user data from a form, stores it in a database, and routes leads based on their profession using rule-based automation.

It simulates a real-world lead management pipeline where incoming users are automatically categorized without manual intervention.

---

## Demo Video
Watch the project in action:  
https://youtu.be/drP4KSUI7Fs?si=Esu1Fm_TKHl0lipq

---

## Features
- Form submission trigger
- Automatic record creation
- Rule-based lead routing
- Lead segmentation by profession:
  - Software Developer
  - Graphic Designer
  - AI Engineer
- Structured data storage

---

## Workflow Explanation
1. User submits a form
2. A new record is created in the database
3. A switch (rule-based logic) checks the profession field
4. Lead is routed to the appropriate category
5. Record is updated accordingly

---

## Screenshots

### Workflow Automation
![Workflow](screenshots/workflow.jpeg)

### Database View
![Database](screenshots/airtable.jpeg)

## Tech Stack
- Workflow Automation Tool (n8n)
- Database (Airtable)
- Conditional Logic (rule-based routing)

---

## Setup Instructions
1. Import the workflow JSON file into your automation tool
2. Set up the form fields:
   - Name
   - Age
   - Mobile Number
   - Profession
3. Connect your database
4. Configure routing rules based on profession
5. Run the workflow

---

## Use Cases
- Lead management for startups
- Client segmentation for agencies
- Automated onboarding systems

---

## Future Improvements
- Email or SMS notifications
- CRM integration (HubSpot, Salesforce)
- Lead scoring system
- Analytics dashboard

---

## Author
Aryan Ajmani
