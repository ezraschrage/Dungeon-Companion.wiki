# Technologies and Technical Challenges

## Backend: MongoDB/Express
Each character sheet requires a large number of inputs from the user with many derivative statistics. This necessitates careful communication with the React frontend in order to avoid conflicts arising.

The technical challenge is to only provide the information that is necessary to transfer to minimize the amount sent in each server action and at the same time, having the right amount of information for the game to run smoothly.

Rule specific data will be retrieved from the [D&D 5th Edition SRD API](https://github.com/bagelbits/5e-srd-api)

## Frontend: React/Node.js

The basic UX will be started on the app splash page. Users will login or create and account and be redirected to their dashboard, where they can navigate to individual pages and access core functionalities. Additional functionality can be added in a modular way, and the frontend design process should reflect this design feature.

Technical challenges for the frontend:
- Parsing data pulled from MongoDB and organizing components.
- Setting up axios to request from third-party APIs. 
- React component creation based on third-party json response.
- Keeping the UX smooth and responsive Battle Assistance.
- Applying appropriate calculations based on user data to generate correct character sheet.


