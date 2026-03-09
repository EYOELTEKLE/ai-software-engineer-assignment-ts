The bug was in `HttpClient.request()` when `api: true` and `oauth2Token` was a plain object (for example from serialization/deserialization). The refresh logic only refreshed when the token was missing or when it was an expired `OAuth2Token` instance.

That happened because the condition used `instanceof OAuth2Token` before checking expiration, so a plain object token was truthy but failed the `instanceof` branch. As a result, no refresh happened, and no Authorization header was set.

The fix makes the condition refresh whenever the token is missing, not an `OAuth2Token` instance, or expired. This ensures non-instance token shapes are treated as invalid and replaced with a valid fresh token. Then the existing header assignment path works normally.

One realistic case not covered: a token that is an `OAuth2Token` instance but expires during a long request pipeline after header generation. These tests only validate pre-request token state, not in-flight expiration timing behavior.
