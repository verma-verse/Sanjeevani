# Sanjeevani :health_worker:
### Project made under AVISHKAR 2k21 :trophy: :1st_place_medal:

## Idea:
  We thought of making a website which will allow **doctors, patients and hospitals to login / signup**. Patient should be able to **take appointments, upload reports, make voice, video calls**
  to the doctor (after appointment). 
  *Doctors can keep secret notes for patients*, can **update patient's condition**.
  Patients can see their **nearby hospitals, labs, clinics**, etc. and then take appointments.
  
## Tech Stacks
  1. Used React and tailwind for frontend.
  1. Used Node & express in the backend, MongoDb for the database.
  1. Used Mapbox for creating maps, nodemailer for sending mails, mongoose for modelling data, jsonwebtoken, cookie-parser for handling cookies, bcrypt for hashing password, nodemon as development dependency for running backend server.
 
 The site is live at: https://sanjeevani-avishkar-2k21.netlify.app/ 
  
 ## Thankyou :pray:


## Project structure

- `frontend/` — React application, Tailwind CSS, maps and PeerJS integration.
- `backend/` — Node/Express API and MongoDB models, authentication and mail integration.

## Local development

Use a development MongoDB instance and test-only credentials. From `backend/`, run `npm ci`, configure `MONGO_URI` and review the other authentication, email and OAuth settings before running `npm start` (port 8080). In another terminal, run `cd frontend && npm ci && npm start`. Configure the frontend to use the local API and any required map/peer settings. Never connect this college prototype to real patient data or production credentials. The historical deployment link above is not verified as active.

This repository is a team project fork. Credit remains with the original contributors; the fork contains additional implementation work, including OAuth and PeerJS-related changes.
