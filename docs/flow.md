4.1 Login: getting an entry pass

You enter email and password → the server checks them → you get two passes. The short one is used for each request. The long one gets you a new short one when it expires.

Hash (bcrypt): a scrambled, one-way form of the password. A stolen database doesn't directly show passwords.
Access and refresh token: the short pass and the long pass.
httpOnly, Secure cookie: browser storage that page scripts can't read, sent only over HTTPS.
Rotate: each refresh token is used once, then replaced. If an old one reappears, it may be stolen, so you're logged out.
CSRF: another website tricking your browser into sending a request while you're logged in.

4.2 Creating a monitor: giving the guard an address

You enter a URL → it's checked → saved → a repeating alarm is set.

Validate: check that the input is correct and safe.
Job Scheduler: the repeating alarm, such as "check every minute".
Reconcile: compare the saved monitors with the alarms and fix any mismatch.

4.3 Health check: the guard's visit

Alarm rings → worker visits the site → 2 failures open an incident → alert → 2 successes close it.

Worker: a background program that does this work.
Lock: a "busy" sign, so two workers don't check the same monitor together.
Transaction: several database changes that all happen, or none do.
Commit: the moment those changes are saved permanently.
Outbox: a to-do list of alerts, saved along with the incident, so a crash doesn't lose them.

4.4 Live updates: the screen changes itself

WebSocket: a connection that stays open, so the server can send news at any time.
Socket ticket: a one-time entry pass for that connection.
Publish: announce "site is down" through Redis, which the API is listening to.
Room: a group of connections, one per organization, so news reaches only its members.

4.5 Alerts: telling people

Retry with backoff: try again after growing gaps, such as 1, 2 and 4 minutes.
At least once: the system would rather send an alert twice than miss it.
Event ID: a unique number that lets the receiver ignore a repeat.