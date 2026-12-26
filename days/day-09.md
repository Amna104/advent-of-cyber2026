# Day 09

## What I did

I logged in with the portal credentials and opened my own account page:

```text
account.php?user_id=54
```

I changed the `user_id` value in the URL to `1` and received the Head of Security's private account page with a `200` response.

The request showed that changing one predictable identifier allowed me to view another subscriber's account.

## What I found

This is an Insecure Direct Object Reference (IDOR). An IDOR occurs when an application exposes an object reference and does not verify whether the current user is allowed to access that object.

The flow was:

- Logged in with the portal credentials
- Opened `account.php?user_id=54`
- Changed `user_id` to `1`
- Received another user's private account page

Changing one predictable identifier to read another user's private data is the core of an IDOR vulnerability.

## Useful note

To test whether the server is missing authorization rather than only authentication, replay the same account request without the session cookie:

```bash
curl -i "http://<target>/account.php?user_id=1"
```

If the page is still returned with `200`, the server is not properly checking access for the requested object.

## What I learned

- User IDs in URLs should not be trusted as authorization controls.
- Predictable identifiers can expose private resources.
- Authentication proves who a user is, while authorization determines what the user may access.
- IDOR testing should check whether users can access objects belonging to other users.
- Developers should verify object ownership or permissions on every request.

