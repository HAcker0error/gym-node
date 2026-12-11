# Node liveness: Gym check-in

Lets members check in at the turnstile with their face. I put this together in JavaScript for Node liveness.

Member looks at the camera, turnstile gets a result in about a second.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Getting it running

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Gotchas

There is no auth on this endpoint. Put it behind something before you expose it.

Fixes and questions are welcome. Open an issue if something breaks.
