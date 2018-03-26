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
