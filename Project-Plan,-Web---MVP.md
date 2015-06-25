The plan is to get the following functionalities on the road. The simplest version that can function end to end will be a MVP and will be deployed. 

#Features
##Lists of Lectures
The following lists will be available 
- **Trending** - List of lectures that are trending. Trending state will be by the rating a lecture gets and how much it is listened and completed. 
- **Recent** - Lectures that were uploaded recently.
- **By Speaker** - This is a list of all speakers by alphabetical order. When selected a single Speaker, the page would have details about the speaker, along with all the lectures ordered by the date it was conducted. Latest at top. 
- **By Topic** - A topic cloud will be show and, user can select one or more topics by toggling them to see lectures that fit the criteria. Topics are essentially the tags used in a Lecture. Languages will be shown here as well to be able to filter.
- **Favorites** - Available only for a logged in user. The saved favorite lectures. 
- **Want to listen** - Available only for a logged in user. The user's playlist. List of all the lectures in the order it was added.
- **Listened** - All lectures that user started listening to. Completed once will be shown differently. The once that are half way can be played from the place it was last paused/stopped.

##Player
The player at a given time can play one or part of a Lecture. It will have the standard controls to Play/Pause, Volume Control, Mute, Timeline, and display basic details about the lecture such as the title and the Speaker and so on. In addition the user can favorite or rate a lecture while it is playing. In case of lectures that have multiple files, the player will provision moving between files/parts. 
##Playlist/Want to Listen
The playlist will be alongside to the player, which can contain any amount of lectures. They will play in the order they were added. Only limited number will be shown in the Playlist. All of the playlist can be seen in the **Want to Listen** menu.
#Scenarios
Based on the user's login state the following menu items will be shown.
###Anonymous User
- Trending
- Recent
- By Speaker
- By Topic
- Upload - Redirects to login
- About
- Login/Signup
- Blog

###Logged In User
- Trending (Landing)
- Recent
- My 
     - Favorites
     - Want to listen
     - Listened
- By Speaker
- By Topic
- Upload
- About
- Login/Signup
- Blog