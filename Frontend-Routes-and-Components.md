## Frontend Routes and Components

Our basic components are organized as follows:

* Root
  * App
   
The session routes render components in the App component

* /
  * Login Session Form
* /signup
  * Signup Session Form

Upon login, we add the following components into the App: 

* NavBar 
* SideBar
* (main component goes here)
* Footer

The remaining routes, defined in App, render components between NavBar, SideBar, and Footer.

* /home
  * NoteIndex
  * NoteIndexItem
  * NewNote
* /notes/:note_id/edit
  * NoteEdit
* /labels/:label_id
  * NoteIndex
  * NoteIndexItem
  * NewNote
* /search
  * AttributesIndex
  * AttributesIndexItem