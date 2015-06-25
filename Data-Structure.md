The initial breakdown of the data structure. Should be updated as it is changed. Also refer to [server/fixtures.js](https://github.com/hiraash/islamify/blob/master/server/fixtures.js).

### Speaker
- Salutation
- Full Name
- Nationality
- Picture
- Bio
- Facebook Page
- Website
- User ID
- Created By
- Created On

###Lecture
- Audio [ ]
     - File
     - Type
     - Content Type
     - Length
- Title 
- Speaker
- Location
- Date/Time
- Language
- Tags/Topics [ ]
- Length
- Ratings [ ]
     - User
     - Rating
- Listens
- Last Listened
- Created By
- Uploaded Date

###User
- Facebook Connect
- Listened [ ]
     - Speech
     - Date/Time
     - Completed (time as long or -1 to indicate completed)
- Playlist [ ]
     - Speech
- Favorites [ ]
     - Speech
- Preferred languages [ ]