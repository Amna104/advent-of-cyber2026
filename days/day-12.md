# Day 12

## What I did

I used the portal to test the investigation-token business rule.

I clicked **Issue Investigation Token** once, issued a token, and then clicked it again. The second request was rejected with a `409` response, confirming that the system normally allows only one token.

I also prepared a Python script named `race.py` to send concurrent `POST` requests to the token-issuance endpoint.

The script sent ten near-simultaneous requests to report 12.

```python
# Conceptual concurrent POST test
import requests
from concurrent.futures import ThreadPoolExecutor

url = "http://<target>/issue-token"
payload = {"report_id": 12}

with ThreadPoolExecutor(max_workers=10) as executor:
    responses = [
        executor.submit(requests.post, url, json=payload)
        for _ in range(10)
    ]

for response in responses:
    print(response.result().status_code)
```

## What I found

Every concurrent request returned `409` because report 12 already had a token.

The test flow was:

- Loaded the portal
- Issued one token successfully
- Ran `race.py` against report 12
- All ten concurrent requests were rejected

The result meant the portal's existing one-token check prevented this run from testing the race condition. The report was no longer in a clean state.

## Useful note

Reset the lab to a clean state before every race-condition test. Otherwise, earlier requests or normal portal clicks can leave the record changed and cause every concurrent request to be rejected.

## What I learned

- A race condition involves concurrent requests reaching a state-changing endpoint.
- Sending parallel requests can expose time-of-check-to-time-of-use flaws.
- Normal behaviour should be tested before the race test to establish the expected rule.
- Test state must be reset before concurrent testing.
- A `409` response can confirm that a rule is being enforced, but it does not prove that a race will occur..

