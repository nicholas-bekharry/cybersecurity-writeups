# Lab Write-up: Username Enumeration via Response Timing

**Source:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-response-timing)
**Category:** Authentication vulnerabilities → Password-based
**Vulnerability type:** Username enumeration via timing side-channel

---

## Overview

| **Goal**              | Enumerate a valid username, brute-force that user's password, then access their account page |
| --------------------- | -------------------------------------------------------------------------------------------- |
| **Given credentials** | `wiener:peter` (your own low-privilege test account)                                         |
| **Key obstacle**      | IP-based brute-force protection                                                              |

---

## The Concept

Many login endpoints try to give identical error messages for "user doesn't exist" and "wrong password" to avoid enumeration. But the *processing time* can still leak information, even when the response text never changes.

A common (flawed) implementation pattern looks like this:

1. Look up the username in the database.
2. **If found** → hash the submitted password and compare it to the stored hash.
3. **If not found** → return an error immediately, skipping the hash step entirely.

Password hashing algorithms (bcrypt, PBKDF2, etc.) are deliberately slow, and their cost often scales with input length. Since hashing *only happens when the username is valid*, submitting a very long password against a valid username causes a measurably longer response time than the same request against an invalid one. This creates a timing oracle for username validity with no error-message difference required.

---

## Step-by-Step Solution

### 1. Capture a baseline request

With Burp running, submit a bogus username/password on the login form, intercept the `POST /login` request, and send it to Burp Repeater. Try a few different values and confirm the error message is identical for "bad username" vs. "bad password."



### 2. Bypass the IP-based rate limiting

The lab throttles/blocks your IP after too many failed logins. Test whether the app honors the `X-Forwarded-For` header: if so, you can spoof a different "source IP" on each request and sidestep the block, since the app trusts the header for its client-IP logic.

### 3. Confirm the timing signal

Keep experimenting with usernames/passwords in Repeater, paying attention to response time:

- **Invalid username** → response comes back quickly and consistently, regardless of password.
- **Valid username** (test with your own `wiener`) → response takes noticeably longer, and the delay scales with the length of the password sent.

![](/home/nic/.var/app/com.github.marktext.marktext/config/marktext/images/2026-07-11-17-16-01-image.png)

![](/home/nic/.var/app/com.github.marktext.marktext/config/marktext/images/2026-07-11-17-16-33-image.png)

### 4. Automate username enumeration with Intruder (Pitchfork attack)

- Send the request to Intruder, choose **Pitchfork** as the attack type.
- Set the password field to one fixed, very long string (~100 characters)  this exaggerates the timing gap for a valid username.
- Add two payload positions:
  - **`X-Forwarded-For` value** → payload type **Numbers**, range 1–100, step 1, 0 fraction digits (generates distinct spoofed IPs to avoid the block).
  - **`username` parameter** → your candidate username wordlist.
- Run the attack.

### 5. Spot the outlier

In the results table, add the **Response received** / **Response completed** columns (via the Columns button). Scan for a request whose timing is significantly higher than the rest. Re-send that specific request a few times to confirm the delay is consistent so that username is your target.

<img src="file:///home/nic/.var/app/com.github.marktext.marktext/config/marktext/images/2026-07-11-17-20-38-image.png" title="" alt="" width="711">

### 6. Brute-force the password

Set up a second Intruder attack against the same request:

- Keep the `X-Forwarded-For` payload position (needed again to avoid the IP block) with another number range.
- Fix `username` to the one you identified.
- Add a payload position on `password`, loaded with the candidate password wordlist.
- Run it and look for the response with a **302** status code which means successful login, revealing the correct password.

![](/home/nic/.var/app/com.github.marktext.marktext/config/marktext/images/2026-07-11-17-21-08-image.png)

![](/home/nic/.var/app/com.github.marktext.marktext/config/marktext/images/2026-07-11-17-25-01-image.png)

### 7. Log in and solve

Log in with the discovered username/password pair and load the account page to complete the lab.

> **Note:** It's also possible to brute-force the login using a single Cluster Bomb attack. However, enumerating a valid username first (as above) is generally far more efficient, since you're not testing every password against every username.

![](/home/nic/.var/app/com.github.marktext.marktext/config/marktext/images/2026-07-11-17-25-31-image.png)

---

## Prevention

Closing this hole means fixing two separate issues: the timing side-channel itself, and the trust in `X-Forwarded-For` that let the timing attack be automated at scale.

### 1. Eliminate the timing difference

The root cause is that expensive work (password hashing/comparison) only happens when the username is valid.

- **Always perform a hash comparison, even for unknown usernames.** If the username doesn't exist, hash the submitted password against a dummy/precomputed hash anyway, so the code path costs the same either way.

- **Normalize response time artificially.** Add a fixed minimum response time, or pad fast responses up to a set floor, so fast and slow paths converge. This is a blunt but effective backstop even if some asymmetry remains elsewhere in the code.
- **Cap password length early**, before any expensive processing, and reject oversized input identically regardless of username validity. This prevents attackers from amplifying the timing gap with very long passwords.

### 2. Make error responses indistinguishable

Even independent of timing:

- Return the **same status code, error message, and response size/structure** for "bad username" and "bad password."
- Avoid subtle differences like different cookies being set, different redirect behavior, or field-level validation happening only after username existence is confirmed.

### 3. Don't trust client-controlled headers for security decisions

The lab's rate-limiting was trivially bypassed via `X-Forwarded-For` spoofing, which is what enabled brute-forcing at scale.

- **Only honor `X-Forwarded-For`** (or similar headers) if set by a proxy/load balancer you control; strip or overwrite any client-supplied value before it reaches your app.
- Determine the "real" client IP from the trusted proxy layer, not from user-supplied headers.
- If multiple proxy hops are involved, use a well-vetted library that validates the header against a known list of trusted proxies rather than blindly trusting the first or last entry.

### 4. Add defense-in-depth against brute-forcing generally

- **Rate-limit by account, not just by IP**: lock or slow down after N failed attempts on a given username, independent of source IP.
- **CAPTCHA or progressive delays** after repeated failures from any source.
- **Multi-factor authentication**, so a correctly guessed password alone isn't sufficient.
- **Monitor and alert** on abnormal patterns (many usernames tried from rotating IPs/headers, unusually long password fields)  this attack's signature (long password + IP rotation) is fairly recognizable.

### 
