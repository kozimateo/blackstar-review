# Black Star · Review

Test an approval flow that binds a proposed action to a specific target.

![Running Black Star · Review interface](docs/interface.webp)

## Run locally

Use Python 3.12. Only the Python standard library is needed.

```sh
python run.py
```

Open [127.0.0.1:8090](http://127.0.0.1:8090/). Stop the server with Ctrl+C before starting another tool on this port. Keep the server on loopback.

## Using Review

Choose highlight, preview or scroll. Enter a target ID, propose the action and accept or reject it. Import `createReview` from `public/index.mjs` to exercise the state machine directly.

## Data and limitations

Decisions stay in memory. This study demonstrates approval state and does not execute actions on another application.

## Browser check

Propose and approve one action. Verify that a second approval is disabled. To run the included check, install the test dependencies in a clean environment after the steps above and stop the app first.

```sh
python -m pip install playwright
python -m playwright install chromium
python test_browser.py
```

[Black Star suite](https://github.com/kozimateo/blackstar) · [AGPL-3.0](LICENSE)
