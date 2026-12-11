# Node liveness example: claim holder check

Here is a Node liveness project in JavaScript that handles this case. Confirms the person filing an insurance claim is the policy holder.

The claimant takes a selfie at submission and we match it to the policy photo on file.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Things to know

There is no auth on this endpoint. Put it behind something before you expose it.

Not production code. Review the thresholds before you ship anything.
