* **Issue**: When you create a timer, the timer doesn't start ticking.

  **Reasons**: The frontend triggers an event "create-and-start-timer" which
  send a "create-and-start-timer" command to the server and it recieves a
  "start-timer" command, which triggers the "start-timer" event on the
  brower. This should have worked but doesn't because something in
  "create-and-start-timer" makes the state of the timer "running".

* **Issue**: When you refresh the browser, the timer start starts from
  teh old value

  **reason**: The timer state is stored in localstorage, and the
  browser reloads it from there on tab refresh.

  **solution**: Get teh state of the timer from the server.

* **Issue**: You can create two timer

* **Enhancement**: Show an error when the connection is lost

  **solutions**: We already get ping responses from web sockets, you
  just need to monitor if the connection is lost.

* **Enhancement**: Show errors on the UI

* **Issue**: You should not be able to start a timer on a previous
  day; you should only be able to log the no. of hours worked.

* **Issue**: Data from server is not loaded if db is present in
  localstorage. (ie. requests to /api/me, /api/projects, /api/timers)


* **Issue**: On reload, when the localstorage is not present, The UI
  doesn't start a timer if one is already running on the server.

* **Issue**: Updating a timer using the "edit" button sends lot of
  "update" commands.

* **Issue**: Updating the timer using the "edit" button didn't call
  "update-timer" function.

* **Issue**: In Chrome, after you refresh the timetracker page without logging
  in, it shows the signed in page but shows "auth failure" errors on
  the console. After logging in, if you refresh the page same thing
  happen. We couldn't reproduce the issue in an incognito window or on
  firefox, so maybe it is some cookiee issue.

  * There were two instances of time tracker on Google Chrome and the
	issue went away when we closed all but one, though we were not
	able to reproduce the issue by again opening two instances and
	signing out and signing in again or doing hard refreshes.

  * The issue also appears (sometimes) when there isn't another instance of
	timetracker on another tab. Ideally, when you signout, the
	localstorage should be cleared, but it is still there. We are
	investigating it now.

  * The logout function first tries to close the socket connection and
	then tries to clear the local storage. It get errors while closing
	the socket connection and it looks like because of it doesn't
	clear the local storage.

* **Issue**: The map for `timers` in local storage has two keys
  `elapsed` and `duration` which appears to the same thing.

## Side Notes

* The browser keeps everything in the localstore and doesn't sync with
  the server even on page hard refersh. I think it is a broken design,
  maybe we should not store anything on the localstorage, that will
  help mitigate the issues of inconsistent state and sync, across
  browsers.
