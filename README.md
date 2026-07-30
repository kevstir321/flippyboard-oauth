# FlippyBoard OAuth Relay

Minimal static redirect page for returning a Google OAuth response to a
FlippyBoard instance on the local network. It stores no credentials or tokens.
The authorization code is protected by PKCE and one-time state validation on
the FlippyBoard server.
