## seasonedApi
### plex/requestRepository.js
* add to DB so can have a admin page
* try a cache hit on the movie item
* get the mail adr from global location (easy to add)

### seasoned/strayRepository.js
* Add error handling!! StrayRepository.ERROR

## Client
### components/MovieObject.jsx
* move this to separate files
* set the poster image async by updating the dom after this is returned

### components/SearchRequest.jsx
* add option for searching multi, movies or tv shows

## App
### classedStray.py
* verify that it is a file
* don't get a list in subtitlePath
* Setup script
* What if item in db is not in this list?
* Log to error file
* 