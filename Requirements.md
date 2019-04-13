# The Project Goal
This project intents to contain 
- a **wiki** for a personal D&D campaign and
- a **web app** for managing playlists for certain story points

# Requirements
This includes (but is not limited to) the following requirements.

## wiki
The wiki should include:
- a _personal page_ for every player where they can edit, expand and review their background story
- a section of the character page that contains extended information only visible to the current active game master
- a private section of this page which is only visible to the specific player
- pages to collect all informations regarding the game world (like calendar, geography, a map)
- pages to collect extensions to the D&D lore (like the alchemy system)
- pages to summerize the core D&D lore
- checklists for starting a game session or wrapping a session up
- a _game master space_ (each player can have it) where they can maintain and develop their own story
- this _campaign pages_ can contain hidden sections (parts no one should know about yet) and visible sections which enable the players to review the story

## web app
The spotify remote control web-app should implement:
- a mechanism to authenticate the current user to spotify
- a function to bind a spotify-playlist to a "dash button"
- ways to sort / categorize the dash buttons (e.g. "combat", "forest", ...)
- a function to play a selected playlist / dash-button on a specified device (e.g. Computer, Smartphone, etc.)
- ways to manage devices (i.e. discover devices, select active device, set default device etc.)
- preconfigured categories for playlists
- ways to configure playlist-options (shuffle mode etc.) per dash-button
- nested categories are **not** allowed
- dash-buttons should be global, not per user
- if possible, it should not be necessary to log into spotify every time a user logs into the web-app