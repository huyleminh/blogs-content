# TLS Handshake Sequence Diagrams

## TLS 1.2 Handshake (RSA Key Exchange)

```
Client                                                Server
  |                                                      |
  |  1. ClientHello                                      |
  |  (TLS version, cipher suites,                        |
  |   client random, session ID)                         |
  |----------------------------------------------------->|
  |                                                      |
  |                              2. ServerHello          |
  |                  (chosen cipher suite, server random, |
  |                              session ID, TLS version)|
  |<-----------------------------------------------------|
  |                                                      |
  |                              3. Certificate          |
  |                     (server's SSL/TLS certificate     |
  |                      containing public key)          |
  |<-----------------------------------------------------|
  |                                                      |
  |                         4. ServerKeyExchange          |
  |                  (only for DHE/ECDHE cipher suites -  |
  |                   skipped for pure RSA)               |
  |<-----------------------------------------------------|
  |                                                      |
  |                          5. ServerHelloDone           |
  |<-----------------------------------------------------|
  |                                                      |
  |  6. ClientKeyExchange                                |
  |  (pre-master secret encrypted                        |
  |   with server's public key)                          |
  |----------------------------------------------------->|
  |                                                      |
  |  7. ChangeCipherSpec                                 |
  |  (signals switch to encrypted communication)         |
  |----------------------------------------------------->|
  |                                                      |
  |  8. Finished                                         |
  |  (encrypted with session keys)                       |
  |----------------------------------------------------->|
  |                                                      |
  |                        9. ChangeCipherSpec            |
  |<-----------------------------------------------------|
  |                                                      |
  |                              10. Finished             |
  |                     (encrypted with session keys)     |
  |<-----------------------------------------------------|
  |                                                      |
  |  =============== SECURE CONNECTION ================  |
  |  Application Data <-------------------------->       |
  |                                                      |
```

**Key derivation (TLS 1.2 RSA):**
1. Client generates **pre-master secret** (random value)
2. Encrypts it with server's public key from the certificate
3. Both sides derive the **master secret** from: pre-master secret + client random + server random
4. Session keys (encryption + MAC) are derived from the master secret

---

## TLS 1.2 Handshake (Diffie-Hellman Ephemeral / ECDHE)

```
Client                                                Server
  |                                                      |
  |  1. ClientHello                                      |
  |  (TLS version, cipher suites,                        |
  |   client random)                                     |
  |----------------------------------------------------->|
  |                                                      |
  |                              2. ServerHello          |
  |                     (chosen cipher suite,             |
  |                              server random)          |
  |<-----------------------------------------------------|
  |                                                      |
  |                              3. Certificate          |
  |<-----------------------------------------------------|
  |                                                      |
  |                         4. ServerKeyExchange          |
  |                  (DH/ECDH parameters + server's       |
  |                   DH public value, signed with        |
  |                   server's private key)               |
  |<-----------------------------------------------------|
  |                                                      |
  |                          5. ServerHelloDone           |
  |<-----------------------------------------------------|
  |                                                      |
  |  6. ClientKeyExchange                                |
  |  (client's DH public value)                          |
  |----------------------------------------------------->|
  |                                                      |
  |  7. ChangeCipherSpec                                 |
  |----------------------------------------------------->|
  |                                                      |
  |  8. Finished                                         |
  |----------------------------------------------------->|
  |                                                      |
  |                        9. ChangeCipherSpec            |
  |<-----------------------------------------------------|
  |                                                      |
  |                              10. Finished             |
  |<-----------------------------------------------------|
  |                                                      |
  |  =============== SECURE CONNECTION ================  |
  |                                                      |
```

**Key derivation (DHE/ECDHE):**
1. Both sides exchange DH public values
2. Both independently compute the **pre-master secret** (shared DH secret)
3. Master secret = PRF(pre-master secret, client random, server random)
4. Provides **forward secrecy** — compromising the server's long-term key does NOT reveal past session keys

---

## TLS 1.3 Handshake (1-RTT)

TLS 1.3 reduces the handshake to **1 round trip** (down from 2 in TLS 1.2).

```
Client                                                Server
  |                                                      |
  |  1. ClientHello                                      |
  |  + supported_versions (TLS 1.3)                      |
  |  + key_share (client's ECDHE public key)             |
  |  + signature_algorithms                              |
  |  + supported_groups                                  |
  |----------------------------------------------------->|
  |                                                      |
  |                              2. ServerHello          |
  |                  + key_share (server's ECDHE key)     |
  |                  + supported_versions                 |
  |<-----------------------------------------------------|
  |                                                      |
  |              {EncryptedExtensions}                    |
  |              {Certificate}                            |
  |              {CertificateVerify}                      |
  |              {Finished}                               |
  |<-----------------------------------------------------|
  |                                                      |
  |  {Finished}                                          |
  |----------------------------------------------------->|
  |                                                      |
  |  =============== SECURE CONNECTION ================  |
  |  Application Data <-------------------------->       |
  |                                                      |
```

`{ }` = encrypted messages (server encrypts from EncryptedExtensions onward)

**What changed in TLS 1.3:**
- Only **1 round trip** instead of 2
- Client sends its key share **speculatively** in ClientHello
- Server responds with its key share, then immediately sends encrypted certificate + finished
- Removed: RSA key exchange, static DH, ChangeCipherSpec, renegotiation
- All cipher suites use **AEAD** (e.g., AES-GCM, ChaCha20-Poly1305)
- **Forward secrecy is mandatory** (only ephemeral DH/ECDHE)

---

## TLS 1.3 Handshake (0-RTT Resumption)

For resumed sessions, TLS 1.3 can send data in **0 round trips**.

```
Client                                                Server
  |                                                      |
  |  1. ClientHello                                      |
  |  + early_data (0-RTT application data)               |
  |  + pre_shared_key (PSK from prior session)           |
  |  + key_share                                         |
  |----------------------------------------------------->|
  |                                                      |
  |                              2. ServerHello          |
  |                  + pre_shared_key                     |
  |                  + key_share                          |
  |<-----------------------------------------------------|
  |                                                      |
  |              {EncryptedExtensions}                    |
  |              {Finished}                               |
  |<-----------------------------------------------------|
  |                                                      |
  |  {EndOfEarlyData}                                    |
  |  {Finished}                                          |
  |----------------------------------------------------->|
  |                                                      |
  |  =============== SECURE CONNECTION ================  |
  |                                                      |
```

**0-RTT caveat:** Early data is **not replay-protected** — servers must handle it carefully (idempotent requests only).

---

## Summary Comparison

| Feature                  | TLS 1.2 (RSA)     | TLS 1.2 (ECDHE)   | TLS 1.3          |
|--------------------------|--------------------|--------------------|-------------------|
| Round trips              | 2                  | 2                  | 1 (or 0 resumed) |
| Forward secrecy          | No                 | Yes                | Yes (mandatory)   |
| Server messages          | 5                  | 5                  | 2 (+ encrypted)   |
| Client messages          | 3                  | 3                  | 2                 |
| Key exchange             | RSA encrypt        | DH/ECDH            | ECDHE only        |
| Encryption starts after  | Finished           | Finished           | ServerHello       |

---

## Deep Dive: RSA Key Roles in TLS 1.2

**Server's public key** (from the certificate):
- Used by the client to **encrypt** the pre-master secret
- Anyone can see it — only the server can decrypt

**Server's private key** (kept secret on the server):
- Used by the server to **decrypt** the pre-master secret
- Compromising it breaks ALL recorded past sessions (no forward secrecy)

```
Client                                         Server
  |                                               |
  |  "Here's a secret, encrypted with             |
  |   your public key"                            |
  |  [pre-master secret]---encrypt(pub key)------>|
  |                                               |
  |                       decrypt(private key)    |
  |                       --> pre-master secret    |
```

### Session Key Derivation (3 steps)

```
Step 1: Client generates a random pre-master secret (48 bytes)
        ↓
Step 2: Both sides independently compute:

        master_secret = PRF(
            pre-master secret,
            "master secret",
            client_random + server_random
        )

        (PRF = Pseudo-Random Function, e.g. HMAC-SHA256)
        ↓
Step 3: Derive session keys from master secret:

        key_block = PRF(
            master_secret,
            "key expansion",
            server_random + client_random
        )

        Split key_block into:
        ├── client_write_MAC_key    (for message authentication)
        ├── server_write_MAC_key
        ├── client_write_enc_key    (for encryption) ← "session key"
        ├── server_write_enc_key    (for encryption) ← "session key"
        ├── client_write_IV         (initialization vector)
        └── server_write_IV
```

**Why both randoms matter:**
- **client_random** — prevents the server from controlling the key alone
- **server_random** — prevents the client from controlling the key alone
- **pre-master secret** — the actual shared secret only both sides know

Result: **4 separate symmetric keys** (2 for encryption, 2 for MAC), one set per direction.

### After the Handshake: Symmetric Encryption Only

The session keys are the **final keys**. The RSA key pair is no longer used. Everything is symmetric.

```
Handshake (asymmetric)          Data transfer (symmetric)
========================        ========================
RSA only used here              Session keys used here
to exchange pre-master    →     AES-GCM / AES-CBC / ChaCha20
secret securely                 for ALL messages both ways

Slow, one-time                  Fast, every message
```

Each direction uses its own key:
```
Client ──── client_write_enc_key ────→ Server
Client ←─── server_write_enc_key ──── Server
```

Asymmetric crypto (RSA) solves the **key exchange problem** — how do two strangers agree on a shared secret over a public network. Once they have it, symmetric crypto (AES) does the heavy lifting because it's orders of magnitude faster.

---

## Deep Dive: ECDHE — TLS Without RSA Key Exchange

With ECDHE, no one sends a secret encrypted with a public key. Both sides **independently compute the same shared secret** without ever transmitting it.

### The Diffie-Hellman Mechanism

```
Client                                         Server
  |                                               |
  |  Both agree on public parameters:             |
  |  curve (e.g. P-256) and generator point G     |
  |                                               |
  |  Client picks private key: a (random)         |
  |  Computes: A = a × G (public value)           |
  |                                               |
  |  ── sends A ──────────────────────────────→   |
  |                                               |
  |                Server picks private key: b     |
  |                Computes: B = b × G             |
  |                                               |
  |   ←─────────────────────────── sends B ──     |
  |                                               |
  |  Client computes:    Server computes:         |
  |  secret = a × B      secret = b × A          |
  |         = a × b × G         = b × a × G      |
  |                                               |
  |         SAME VALUE ✓                          |
```

**Why it's secure:** An attacker sees A, B, and G, but cannot compute `a × b × G` without knowing `a` or `b`. This is the **Elliptic Curve Discrete Logarithm Problem** — given `A = a × G`, finding `a` is computationally infeasible.

### Color Mixing Analogy

```
Public: yellow paint (everyone knows)

Client                              Server
picks secret: blue                  picks secret: red
mixes: yellow + blue = green        mixes: yellow + red = orange
sends green ──────────→             sends orange
              ←──────────

Client: orange + blue = brown       Server: green + red = brown

SAME color ✓

Attacker sees: yellow, green, orange
But can't unmix to get blue or red
```

### Certificate Role: Signing, Not Encrypting

In ECDHE, the certificate is still present but its role changes:

| | RSA handshake | ECDHE handshake |
|---|---|---|
| Certificate used for | **Encrypting** the pre-master secret | **Signing** the DH parameters (proof of identity) |
| Pre-master secret | Sent encrypted by client | Computed independently by both sides |
| Private key compromise | Past sessions exposed | Past sessions safe (forward secrecy) |

The server signs its DH public value `B` with its certificate private key. This proves "this DH value really came from the real server, not an attacker." But the certificate **never touches the secret itself**.

### Why Forward Secrecy Works

```
RSA:   server private key → decrypts pre-master → derives session key
       If key leaked later → attacker decrypts ALL recorded sessions

ECDHE: server private key → only signed the DH params
       Ephemeral a, b are discarded after handshake
       If key leaked later → attacker still can't recover a or b
       Past sessions remain safe ✓
```

The `a` and `b` values are **ephemeral** — generated fresh for every connection and thrown away. That's the "E" in ECDHE (Ephemeral).

---

## In Practice: Who Handles TLS?

Neither browser JavaScript nor Node.js application code — it's handled by layers below:

```
Your code (browser JS / Node.js)
  ↓
  "fetch('https://google.com')"
  ↓
Browser / Node runtime
  ↓
TLS library (OpenSSL / BoringSSL / NSS)    ← handshake happens HERE
  ↓
TCP (operating system kernel)
  ↓
Network
```

**Browser side:** Chrome uses BoringSSL, Firefox uses NSS. The TLS library automatically generates randoms, pre-master secret, derives session keys, encrypts/decrypts every message. JavaScript never sees any of this.

**Server side (Node.js):** Node uses OpenSSL under the hood. You only provide the certificate and private key:

```js
// Node.js — you just provide cert + key, OpenSSL does the rest
const https = require('https');
https.createServer({
  key: fs.readFileSync('private.key'),
  cert: fs.readFileSync('cert.pem'),
}, (req, res) => {
  res.end('Hello');  // already decrypted for you
});
```

### Private Key vs Certificate

```
openssl genrsa -out private.key 2048          ← just a key pair
openssl req -new -x509 -key private.key \     ← self-signed certificate
  -out cert.pem -days 365
```

```
private.key                    cert.pem (certificate)
═══════════════                ═══════════════════════
Private key                    Public key (from private.key)
                               + Domain name
                               + Issuer (yourself if self-signed, or a CA)
                               + Expiry date
                               + Digital signature
```

**Self-signed** = you signed your own certificate. Browsers reject it because no trusted CA vouched for you. Fine for local dev, not for production.

---

## Production Setup: Cloudflare + Nginx + Node.js

### Architecture (SSL Termination)

```
Browser → Cloudflare (edge) → Nginx (your server) → Node.js
          TLS #1               TLS #2                plain HTTP
          (automatic)          (you configure)        (no TLS)
```

Nginx handles TLS termination — decrypts incoming, encrypts outgoing. Node.js just sees plain HTTP.

### Setup Steps

**1. Browser → Cloudflare:** Automatic. Cloudflare provisions a certificate for your domain.

**2. Cloudflare → Nginx:** Use a Cloudflare Origin Certificate (free, recommended):

```
Cloudflare Dashboard → SSL/TLS → Origin Server → Create Certificate
```

Save the two files on your server:
```
/etc/ssl/cloudflare-origin.pem       # certificate
/etc/ssl/cloudflare-origin.key       # private key
```

**3. Nginx config:**

```nginx
server {
    listen 443 ssl;
    server_name yourdomain.com;

    ssl_certificate     /etc/ssl/cloudflare-origin.pem;
    ssl_certificate_key /etc/ssl/cloudflare-origin.key;

    location / {
        proxy_pass http://localhost:3000;   # plain HTTP to Node
    }
}
```

**4. Node.js — just plain HTTP:**

```js
const http = require('http');
http.createServer((req, res) => {
  res.end('Hello');  // no encryption config needed
}).listen(3000);
```

**5. Cloudflare SSL mode:** Set to **Full (Strict)** in Cloudflare Dashboard → SSL/TLS.

| Piece | What you do |
|-------|------------|
| Browser → Cloudflare | Nothing, automatic |
| Cloudflare → Nginx | Provide cert + key on nginx |
| Nginx → Node.js | Plain HTTP, nothing to do |
| Cloudflare SSL mode | Set to Full (Strict) |
