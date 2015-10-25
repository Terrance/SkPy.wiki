This page provides an outline of the steps required to establish a Skype session over the HTTP API.

## Skype token

This is needed to obtain a registration token for most API needs, but is also used as-is in some Skype user and contact endpoints.

**GET https://login.skype.com/login**

URL parameters:
* `client_id`: `578134`
* `redirect_uri`: `https://web.skype.com`

Pull out the `pie` and `etm` values (both hidden inputs with corresponding ids/names).

If an input field with id `recaptcha_response_field` exists, a Captcha must be completed to login.

**POST https://login.skype.com/login**

URL parameters:
* `client_id`: `578134`
* `redirect_uri`: `https://web.skype.com`

Form fields:
* `username`, `password`: your Skype login details
* `pie`, `etm`: as above
* `timezone_field`: current timezone, in the format `+hh|mm`
* `js_time`: UNIX timestamp, in seconds, must be integer

Skype token can be obtained from a hidden input with name `skypetoken`.  The expiry timestamp is in a hidden input named `expires_in`.

## Registration token

**POST https://client-s.gateway.messenger.live.com/v1/users/ME/endpoints**

Form fields:
* `LockAndKey`: various handshake components
* `Authentication`: Skype token, in the format `skypetoken=...`

The basic format for `LockAndKey` is:

```
appId=msmsgs@msnmsgr.com; time=...; lockAndKeyResponse=...
```

Here, `time` is a UNIX timestamp in the same format as before.  The actual response must be generated through some Skype-specific crypto -- see [`getMac256Hash(...)`](https://github.com/OllieTerrance/SkyPy/blob/master/SkyPy/conn.py) for the algorithm.

In some cases, a call to this endpoint will return a `Location` header pointing to a different subdomain (e.g. `https://db1-client-s.gateway.messenger.live.com`.  In this case, repeat the call using the new URL.  You should use this domain in place of the default one for all other gateway calls.

Registration token can be obtained from the `Set-RegistrationToken` header.  It should be of the following form:

```
registrationToken=...; expires=...; endpointId=...
```

## Event subscriptions

**POST https://client-s.gateway.messenger.live.com/v1/users/ME/endpoints/SELF/subscriptions**

Form data:
* `interestedResources`: list of endpoints to receive events for
* `template`: `raw`
* `channelType`: `httpLongPoll`

The list of resources used here:

```
/v1/threads/ALL
/v1/users/ME/contacts/ALL
/v1/users/ME/conversations/ALL/messages
/v1/users/ME/conversations/ALL/properties
```

## Response codes

* HTTP 429, error code 803: auth rate limit exceeded (~5 minute cooldown)
* error code 729: no endpoint created (need to refresh registration token)

## Static resources

**GET https://static-asm.secure.skypeassets.com/pes/v1/configs/21280e53cdb24cde94cf4d4d0f5cb7c7/views/en**

Retrieve a list of all emoticons and videos, along with shortcuts and visibility.

_The **21280e53cdb24cde94cf4d4d0f5cb7c7** is likely to change as new emoticon packs are released._