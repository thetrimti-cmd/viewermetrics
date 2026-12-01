# Privacy policy — Viewer Metrics Firefox port

Viewer Metrics is a local browser extension for stream viewer analytics. Tracking is initiated by the user. The extension processes viewer usernames, join/leave timestamps, public profile details and aggregate statistics. Potential bot classifications are estimates, not proof.

Tracking uses Twitch requests; no separate analytics service is added by this port. The extension does not intercept authentication headers or collect login credentials. Settings and temporary page state are saved in browser extension storage. Live tracking sessions are held in memory; users can explicitly export data. Delete exported files separately if desired.

Permissions: storage for settings and page state; tabs for opening and locating the dashboard; Twitch host access for the interface and existing data requests. No cookie or request-interception permission is requested. Remove the extension to clear its extension storage.

This project is a fork of Viewer Metrics. See the repository LICENSE.
