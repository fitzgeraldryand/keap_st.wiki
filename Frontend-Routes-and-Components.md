## Frontend Routes and Components

Our components are organized as follows:

* Root
  * App
   
The session route render components in the App component

* /
  * Login Session Form
* /signup
  * Signup Session Form

Upon login, we add the following components into the App: 

* NavBar 
* Sidebar
* (main component goes here)
* Footer

The remaining routes, defined in App, will render components between NavBar and Footer.

* /feed
  * NoteIndex
  * NoteIndexItem
* /users/:userId
  * ProfileComponent
  * ChirpIndex
  * ChirpIndexItem
* /chirps/new
  * ChirpForm
* /chirps/:chirpId
  * ChirpShow
* /chirps/:chirpId/edit
  * ChirpForm