
# Google Calender Synchronisation with Appointments

* request to sync
* show async progress bar
* connect to gcal
* fetch events within range
	- two weeks before and after
	- 
* if no found => display dialog
* display sync window
	- containing list of importable appointments
	- sorted by date 
	- each can be selected/deselected
	- each has a dropdown with clients, best match preselected if available
	- clickable gcal weblink
	- import and abort button

* on import button clicked: do the actual import
	- show async progres bar
	- for each import appointment
		* insert in DB
		* mark event imported in gcal (add timestamp)
		* (refresh UI)
	- stop async, close sync window
