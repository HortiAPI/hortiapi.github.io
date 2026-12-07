---
layout: default
title: Idempotency
permalink: /idempotency
---

# Idempotency

A request can fail on the way back: the server handled it, but the client never got the response. When the client sends the request again, an order could be created twice. The `Idempotency-Key` header prevents that: the server recognises the second request and returns the response of the first one.

## The header

The client makes a key for every new create or update and sends it in the `Idempotency-Key` header. When it sends the same request again, it uses the same key.

```
POST /order
Idempotency-Key: 8e03978e-40d5-43e8-bc93-6894a57f9324
```

- **Make the key yourself.** A UUID is recommended. The maximum length is 255 characters.
- **One key for one request.** A new order gets a new key. Only a request that is sent again keeps its key.
- **Operations:** the header is used by every `POST` that creates or updates: `/article`, `/catalog`, `/company`, `/data`, `/document`, `/facility`, `/feature`, `/good`, `/invoice`, `/order`, `/order-line`, `/stock`, `/supply/order` and `/user`. A search and a stream ignore it.

## Does the server support it

Support is strongly recommended for a server, but not required. A server that applies the header lists `idempotency` in the [discovery](/use-case/discovery) document:

```json
{
  "idempotency": {
    "retention": "PT24H",
    "capabilities": ["order", "supply"]
  }
}
```

- **`retention`** is the time the server remembers a key, as ISO 8601 duration. It is at least 24 hours.
- **`capabilities`** (optional) lists the capabilities whose create and update requests apply the header. When it is not present, the header is applied for every capability of the server. A capability that is not in the list ignores the header.

A server that does not list `idempotency` ignores the header. Sending the request again can then create the item a second time. Check the result first, for example with a search on your own reference.

## What the server does

A key belongs to the caller (the API key) and the operation. The same key from another caller or for another operation is another key.

| Situation | Answer |
| --- | --- |
| The key is new | The request is handled. The response is remembered with the key. |
| Same key, same body | The response of the first request (status and body), with the header `Idempotent-Replayed: true`. The request is not handled again. |
| Same key, another request | 422 [unprocessable-content/idempotency-key-reused](/error/unprocessable-content/idempotency-key-reused) |
| Same key, the first request is still running | 409 [conflict/request-in-progress](/error/conflict/request-in-progress) |
| The key is not valid, for example too long | 400 [bad-request/idempotency-key-invalid](/error/bad-request/idempotency-key-invalid) |

- **Another request** is another body, or the same body with another `x-company-id`, `x-facility-id`, `x-language` or `x-language-mode` header.
- **An error is remembered too.** The same key always gets the same answer, also when that answer is a 4xx or a 5xx. Correct the request, or try again later, with a new key.
- **After a 5xx, check before you send a new key.** A server error can come after the item was stored. Look if the item is there, for example with a search on your own reference.
- **After the retention time the key is forgotten.** A request with that key is then handled as new.

## What the client does

1. Make a key and keep it with the request, before the request is sent.
2. No response (timeout, connection lost): send the same request again with the same key.
3. On 409 `request-in-progress`: wait (the `Retry-After` header gives the number of seconds) and send it again with the same key.
4. On 422 `idempotency-key-reused`: the key is used for something else. This is an error in the client.
5. On another error: the answer stays the same for this key. Send a corrected or later request with a new key.

Do not send a request again after the retention time of the server without checking if the first one arrived.

## .NET

The client sets a key by itself. Pass your own key to an update when you want to send the request again later, see the [C# examples](/dotnet#send-a-request-again-safely). A server built with `HortiApi.Server` applies the header with a middleware, see [Apply the Idempotency-Key](/dotnet#apply-the-idempotency-key).
