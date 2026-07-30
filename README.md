# FlippyBoard OAuth Relay

Minimal static redirect page for returning a Google OAuth response to a
FlippyBoard instance on the local network. It stores no credentials or tokens.
The authorization code is protected by PKCE and one-time state validation on
the FlippyBoard server.

The initiating FlippyBoard instance places its local callback address in the
OAuth state. The relay validates that the destination is a private IP,
localhost, or local hostname and that it uses FlippyBoard's exact callback
path before returning the browser. This lets one relay support Pis at different
LAN addresses without becoming a general-purpose open redirect.
