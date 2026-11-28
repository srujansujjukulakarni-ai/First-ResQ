# First ResQ V2 — Option A: Immediate Assistance

## What this update does
- Adds a prominent SOS button to the existing homepage.
- On SOS activation, immediately reveals a Call 112 action and a separate Call 108 ambulance option.
- Starts the existing GPS flow and existing Cloudflare Worker lookup in parallel with showing emergency call options.
- Preserves the existing hospital/blood-bank Maps navigation and original API endpoint.
- Adds a 12-second timeout to the existing Worker request.
- Makes the SOS status explain whether location/resource lookup succeeded or failed.
- Changes the demo alert wording so it does not falsely claim an alert was sent.

## What it deliberately does NOT do
- It does not automatically place a call. The user must tap the phone link; this avoids accidental calls and respects user choice.
- It does not send notifications to trusted contacts.
- It does not dispatch an ambulance or verify hospital capacity.
- It does not claim a resource is available just because Maps lists it.

## Android / GitHub Pages test checklist
1. Publish this folder to a separate GitHub branch, e.g. `v2-option-a-test`; do not overwrite the live branch yet.
2. Open the preview on Android Chrome over HTTPS.
3. Tap SOS. Confirm the Call 112 and Call 108 links appear immediately.
4. Confirm Android opens the dialer when each call link is tapped; cancel without placing a test emergency call.
5. Grant location permission. Confirm the location flow starts and the existing Worker is called.
6. Deny location permission and retry. Confirm call options remain visible and usable.
7. Test API failure/offline mode. Confirm the page still offers 112/108 and the existing Maps options.
8. Test the existing API's blood-bank failure case. The website should not claim blood-bank results are verified or available.

## Before public launch
- Validate the Worker response schema and data source.
- Verify hospital names, phone numbers, coordinates, opening hours and emergency capabilities.
- Add trusted-contact alerts only after a real delivery service, consent model and delivery receipts are implemented.
- Conduct usability and safety testing with emergency-response professionals.
