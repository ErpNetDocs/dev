# Forcing Sign-In with prompt=login

The `prompt=login` parameter is an optional value you can include in the `/connect/authorize` request. It tells @@name Identity to show the sign-in screen even when the user is already signed in to another app in the same browser.

Use it when your app needs the user to confirm who they are, not just to receive tokens silently from an existing session.

## What it does

When your app sends `prompt=login`:

- @@name Identity displays the sign-in screen instead of issuing tokens silently.
- The user can confirm the same account with any allowed method, including an existing passkey, or sign in with a different account.
- Identity skips the [passkey setup offer](overview.md#passkey-authentication) for this request.

Without `prompt=login`, @@name Identity can reuse an existing session from another app in the same browser. This is the standard single sign-on (SSO) experience.

## When to use it

Send `prompt=login` when your app needs the user to prove their identity, not just to be authenticated. Typical situations:

- A sensitive action that should not inherit a generic SSO session, such as changing payment details or approving a high-value document.
- The user may be switching between identities and your app wants to confirm who is actually at the keyboard.
- Your app is one of many small apps in a marketplace and should establish its own explicit sign-in even when other apps are open in the same browser.

If none of these apply, omit the parameter. SSO will give the user the smoothest experience.

## How sessions behave

<a id="the-user-re-enters-the-same-credentials"></a>

### The user confirms the same account

@@name Identity keeps the existing session ID (`sid`) when the user confirms the same @@name account, even if they switch sign-in methods.

For example, a user signs in to App 1 with Microsoft, then uses a passkey for the same account when App 2 requests `prompt=login`. App 2 receives tokens with the same `sid` and `passkey` in the `amr` claim. App 1 keeps its existing tokens. The user continues to occupy the same [license slot](../../sessions/license-slot.md).

```mermaid
sequenceDiagram
    participant User
    participant App1 as App 1
    participant App2 as App 2
    participant IDP as ERP.net Identity

    Note over App1,IDP: User signed in to App 1 with Microsoft
    User->>App2: Open App 2
    App2->>IDP: /connect/authorize with prompt=login
    IDP->>User: Show sign-in screen
    User->>IDP: Confirm the same account with a passkey
    IDP-->>App2: Return authorization code
    App2->>IDP: Exchange code for tokens
    IDP-->>App2: Issue tokens with the same sid and updated amr
    Note over App1: Keeps working with existing tokens
```

<a id="the-user-enters-different-credentials"></a>

### The user switches accounts

If the user chooses a different @@name account, Identity creates a new session with a different `sid`. The requesting app receives tokens for the new account.

Apps that were signed in as the previous identity keep working with their existing tokens until those tokens expire, then go through their own sign-in.

### First sign-in

If the user has no existing session, Identity shows the regular sign-in screen and creates a session after successful sign-in. It still skips passkey setup for this request.

## Example

A payments app requires fresh authentication before approving a payment, even if the user is already signed in to other apps in the same browser:

```http
GET /id/connect/authorize?
    response_type=code&
    client_id=my.payments.app&
    redirect_uri=https://payments.example.com/auth/callback&
    scope=openid read offline_access&
    state=xyz&
    code_challenge=Oq8sW...&
    code_challenge_method=S256&
    prompt=login HTTP/1.1
Host: instance.my.erp.net
```

The user signs in and the app exchanges the new authorization code for tokens. Before approving the payment, the app should verify that the validated ID token identifies the account that started the payment.

## Things to keep in mind

- **External identity providers.** When the user chooses an OpenID Connect provider, @@name Identity also requests `prompt=login` from that provider. Other providers may reuse an existing session.
- **No global sign-out.** Requesting `prompt=login` leaves other apps signed in.

---

## Learn More

- [**Step-by-Step: Authorization Code Flow**](interactive-apps-step-by-step.md)  
  Walk through the full sign-in and token exchange sequence.

- [**Tokens and Sessions Relationship**](../../sessions/token-session-relationship.md)  
  How sessions start, expire, and reconnect.

- [**License Slot Usage**](../../sessions/license-slot.md)  
  How sessions consume and release license slots.

- [**Common Errors**](interactive-apps-errors.md)  
  Troubleshooting invalid redirects, PKCE mismatches, and token issues.
