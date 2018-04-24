* **Issue**: You can create two timer


  **solutions**: We already get ping responses from web sockets, you
  just need to monitor if the connection is lost. To keep track of websocket timeout, we can store the time for the last ping recieved then have a setInterval dispatched every second which can fire an event if the last time exceeds the current time by certain threshold.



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

  * We were able to reproduce this by manually throwing an error in the function which closes web socket connections.


* It might be better if the server stores the state of the timer rahter than we havign to calculate it in the frontend

* Right now the server sends an `update` command and we figure out if it is start or stop command by started-time fie
ld, it should send seperate commands for both.

* **Issue** There is a client table and functionality in the backend but it doesn't look like it is being used anywhere.

* Invoices have a client field, though it is not connected to the clients table.

* Projects table has no foreign key referencing clients table.

* We are able to create client through the frontend, and we are also able to list clients through the frontend.

* Ensure that localstorage gets cleared out on signout

* When we go to `<timetracker-website>` `index.html` page is loaded which calls
  `core.init()` function which loads the whole compiled clojure-script code,
  which includes pushy and reframe. Now if you go to some other user say
  `/signin`, you get an error because, none of the code necessary to display
  anything has been loaded.  Either you can have a single page application, but
  in case you want to have different urls to parts of application, you can
  1. write seperate `<page>.html` for each url you want and then redirect to html.
  2. You can have urls of type `/#/<page>` which will load the index page, but
     will still give you shareable links. This is the solution which the demo
     app condiut uses. See https://jacekschae.github.io/conduit/#/login

 * An issue with the second approach is that `bidi` which the routing library we are using, doesn't with `#` prefix. Maybe we should use `secretary`.
 * We fixed this issue was serving `index.html` on any page load through changes in nginx config.


* If you directly go to `/sign-in` when you are already signed-in, you see nothign.

* Everytime you go to a new url, all the data from teh server is fetched again.

* Directly going to `/clients/` on the frontend doesn't load the list of clients

## Client

### db.sql

Only does 3 things:
- checks if the user has a particular role
- get list of all clients
- get their point of contactb

* The user role query should probably be in a different place

* Client creation is though HTTP post request instead of web socket as it is in case of timers


## Side Notes

* The browser keeps everything in the localstore and doesn't sync with
  the server even on page hard refersh. I think it is a broken design,
  maybe we should not store anything on the localstorage, that will
  help mitigate the issues of inconsistent state and sync, across
  browsers.


## Outdated Notes

* **Enhancement**: Show an error when the connection is lost


* **Enhancement**: Show errors on the UI

* **Issue**: You should not be able to start a timer on a previous
  day; you should only be able to log the no. of hours worked.

* **Issue**: Data from server is not loaded if db is present in
  localstorage. (ie. requests to /api/me, /api/projects, /api/timers)

* **Issue**: The map for `timers` in local storage has two keys
  `elapsed` and `duration` which appears to the same thing.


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


* **Issue**: On reload, when the localstorage is not present, The UI
  doesn't start a timer if one is already running on the server.

* **Issue**: Updating a timer using the "edit" button sends lot of
  "update" commands.

* **Issue**: Updating the timer using the "edit" button didn't call
  "update-timer" function.
