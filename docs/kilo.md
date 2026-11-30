# KILO: Final Delivery

## Kilo Artifacts
Production App: [PROD app](https://junior.barrycumbie.com/)

Final Release: [Release](https://github.com/ChickenAlfredo1121/Project-Pok-mon-App/releases/tag/v1.0)

### Capabilities
The finished Pokemon Project App has live camera capture to price cards, support for multiple users, card gallary, and personal user collections. In addition to this, the app updates its card databsae once a week and prices once a day.

### Important Decisions
There was no one free API that housed all Pokémon cards with images and prices. Sadly, I decided that not all cards will be provided prices and images, but hopefully with development within TCGDex this will change through the cron job. Cards will be read using Tesseract.js where a photo of the whole card will be taken. Prices will be converted using Frankfurter API.

### What changed after Juliett
After Juliett there were numerous positive changes. This includes:
- Missing images and prices being inputted for numerous cards
- Card reader can now read an entire card, both name and number
- Improved camera accuracy
- User account created
- Cards now show more information for easier identification
- Cron job implemented to update prices and add new cards

### Known Issues
There are 2 main issues known in the application. The first being that not all cards have prices and images, partialy defeating the purpose of the app. Although this is sadly due to no open source options being avaliable for what is missing. The second is that the camera does not have 100% accuracy, especially with full-art cards. When it comes to normal cards it almost always gets it right on the first try. Full-art cards on the other hand shine and have much more content, including words that can confuse the OCR.

### Next Steps
This is the current end of Version 1.0, but if there were to be future development, fixing camera captured card recognition would be the main priority. All other basic functions are working as intended, with only the 2 main issues being left to fix.

### Individual Report
The contents can be found in [individual-report.md](https://github.com/ChickenAlfredo1121/Project-Pok-mon-App/blob/main/docs/individual-report.md)

----------------------

### Handoff test

### What it does
Users takes a photo of their Pokémon card to find the price and add it to their collection. The app finds what the card is using camera capture to return the value in USD.

### users
The primary audience is Pokémon card collectors who would like to know the price of their cards. There can also be visitors that look at prices of cards without logging in to save it to their collection.
 
### Architecture

 
``` text 
Project-Pok-mon-App/
├─ pages/               
│  ├─ Home.html           
│  ├─ CardCollection.html  
│  ├─ User.html            
│  ├─ Nav.js               
│  └─ Filters.js         
├─ server/
│  ├─ mongo.js             
│  └─ jobs/                
└─ docs/                   
```
### Major Dependencies
- Node.js
- Express, Mongo, dotenv
- Tesseract.js
- MongoDB Atlas
- TCGDex API, Frankfurter API

### required env variables
-MONGO_URI: For MongoDB Atlas connection
NODE_ENV: on deployed server, set to production so login cookies are marked secure

### local setup
1. Install Node.js
2. Clone and Install:
```
git clone https://github.com/ChickenAlfredo1121/Project-Pok-mon-App.git
cd Project-Pok-mon-App/server
npm install
```
3. Create server/.env with `MONGO_URI` using your connection string
4. Start server with `node mongo.js`

### Database/data
 MongoDB as mentioned hosts all of the apps data. The database is named pokedata and contains the collections:
 - cards: one document per card containing all information regarding the card
 - usercards: one per user and card containing relevant information
 - users: user specific information
 - sessions: information about sessions
 - jobruns: for cron jobs
 
### Deployment
The app is deployed on a GCP instance that uses pm2 to keep it running on [junior.barrycumbie.com](https://junior.barrycumbie.com/). Render also holds a copy at [project-pok-mon-app.onrender.com](https://project-pok-mon-app.onrender.com).
 
### Integration


### Known Limitations
The known limitations within this app are in two primary areas, camera accuracy and missing information. There is some cards that currently don't have images or prices and the OCR has trouble reading full-art cards at times. 

### Next Moves
If there were to be work done to improve version 1.0, the next steps would be to find a free solution for missing card information. After that improving the accuracy of the camera capture to finish all known issues.


## Integration
The items integrated are:
- TCGDex API
- Frankfurter API
- MongoDB Atlas
- Tesseract.js
- Browser Camera
- GitHub Actions to GCP
- subdomain [junior.barrycumbie.com](https://junior.barrycumbie.com/)

### Ownership + Lifecycle
The entirety of Project Pokémon App is owned by me, except the subdomain which is owned by [@Barry Cumbie](https://github.com/barrycumbie). This includes the repo, GCP, MongoDB, and Render, demo accounts, API Keys, and Secrets.

### Final Cleanup
All unnecessary content has been deleted. The content left that is a fragment of the finished 1.0 version is a personal side project where I would like to try making a local version that implements a different OCR possibly or test different avenues this project could potentially take.

The demo videos can be found here:

[First Demo Video](https://youtu.be/vPXsmZBbln4)

[Latest Demo Video](https://www.youtube.com/watch?v=GfWUXkERSfk)

