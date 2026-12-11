# ID reader Python example: keyless car unlock

Here is a ID reader Python project in Python that handles this case. Unlocks a shared car for the person who booked it.

Driver scans at the car, the unlock service gets a yes or no, and the booking is logged.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Getting it running

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

Not production code. Review the thresholds before you ship anything.
