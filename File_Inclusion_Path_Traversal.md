# TryHackMe — File Inclusion & Path Traversal

**Platform:** TryHackMe (Premium room) | **Topic:** Local/Remote File Inclusion, Path Traversal, LFI-to-RCE
**Target:** `FilePath Lab` (custom vulnerable PHP app)
**Status:** ✅ Completed

---

## Room Overview

This room covers File Inclusion and Path Traversal from the ground up — how they arise from unsanitized file paths passed into server-side `include()` calls, and how they can be escalated all the way to Remote Code Execution (RCE) through session file poisoning, log poisoning, and PHP stream wrappers.

The target is a small custom PHP application ("FilePath Lab") with four playgrounds: **LFI**, **RFI**, **Sessions**, and a general **Playground** endpoint, all built around a vulnerable `?page=` parameter.

---

## 1. Recon — Mapping the Application

Browsing the app's home page shows four exercise areas: Local File Inclusion, Remote File Inclusion, Sessions Exploitation, and a general Playground.

Requests were intercepted in **Burp Suite Proxy** to observe how the app handles the `page` parameter across each area before attempting any payloads.

**Evidence:**
- `screenshots/01-playground-lab-intro.png` — Playground endpoint, "Can you exploit the `?page=` parameter?"
- `screenshots/02-lab-home-menu.png` — App home page listing the four exercise areas
- `screenshots/03-burp-proxy-intercept.png` — Burp Proxy intercepting baseline traffic to the target
- `screenshots/04-burp-repeater-baseline.png` — Baseline request/response for `playground.php` in Repeater, confirming the endpoint (Apache/2.4.41, PHP-backed) before any payloads

---

## 2. Basic LFI — Absolute Path

The simplest test: pass an absolute path directly into the vulnerable `page` parameter and see if the application reads it without any validation.

**Payload:**
```
http://10.130.179.87/playground.php?page=/etc/passwd
```

The application had no filtering at all in this instance and returned the full contents of `/etc/passwd` directly.

**Evidence:** `screenshots/05-absolute-path-etc-passwd.png`

---

## 3. Base Directory Breakout

A more realistic defence requires the supplied path to **start with** an approved base directory (e.g. `/var/www/html`) and blocks the literal substring `../..`. Source pattern:

```php
function containsStr($str, $subStr){
    return strpos($str, $subStr) !== false;
}

if(isset($_GET['page'])){
    if(!containsStr($_GET['page'], '../..') && containsStr($_GET['page'], '/var/www/html')){
        include $_GET['page'];
    } else {
        echo 'You are not allowed to go outside /var/www/html/ directory!';
    }
}
```

**The flaw:** the blacklist check only matches the exact string `../..`. It does **not** match `..//..//` — extra slashes are functionally identical to `../../` once the filesystem resolves the path, but they don't match the blocked string pattern at all. Meanwhile the required prefix (`/var/www/html`) is still present at the very start of the payload, so the second check passes too.

**Payload:**
```
http://10.130.179.87/lfi.php?page=/var/www/html/..//..//..//etc/passwd
```

Both checks pass, and the app resolves straight out to `/etc/passwd`.

**Evidence:**
- `screenshots/09-base-dir-breakout-payload.png` — payload entered in the LFI playground form
- `screenshots/10-base-dir-breakout-result.png` / `screenshots/11-base-dir-breakout-result-2.png` — resulting `/etc/passwd` disclosure

---

## 4. PHP Stream Wrapper — `php://filter`

PHP's `php://filter` wrapper can apply an on-the-fly transformation (e.g. `convert.base64-encode`) to a file as it's read. This is useful for reading files whose contents would otherwise break the page (e.g. PHP source files, which would normally just execute instead of displaying) — the file is base64-encoded during the read, sidestepping execution and rendering issues entirely.

**Payload:**
```
php://filter/convert.base64-encode/resource=/etc/passwd
```

The application returned the base64-encoded contents of `/etc/passwd`, which was then decoded locally to recover the plaintext.

**Evidence:**
- `screenshots/06-php-wrapper-payload-input.png` — payload entered in the Playground form
- `screenshots/07-php-wrapper-base64-output.png` — base64-encoded response returned by the app
- `screenshots/08-base64-decode-result.png` — decoding the response with an external Base64 decoder to confirm it matches `/etc/passwd`

*(Note: `php://filter` combined with `convert.base64-decode` and a `data://` wrapper can also be used to smuggle and execute arbitrary PHP directly, escalating LFI to RCE without needing a file upload or log injection point at all.)*

---

## 5. LFI → RCE via PHP Session File Poisoning

PHP stores session data server-side in files named `sess_<PHPSESSID>` (typically under `/var/lib/php/sessions/`). If an application reflects attacker-controlled input into `$_SESSION`, that input is written verbatim into the session file — and if an LFI vulnerability can then `include()` that same session file, any PHP code planted inside it will execute.

**Vulnerable pattern:**
```php
if(isset($_GET['page'])){
    $_SESSION['page'] = $_GET['page'];
    echo "You're currently in" . $_GET["page"];
    include($_GET['page']);
}
```

**Steps:**
1. Send a PHP payload as the `page` parameter to get it written into the session:
   ```
   http://10.130.179.87/sessions.php?page=<?php+echo+phpinfo();+?>
   ```
2. Read the current session ID from the `PHPSESSID` cookie via browser DevTools.
3. Re-request the same endpoint, this time pointing `page` at the session file itself so it gets `include()`-d and executed:
   ```
   http://10.130.179.87/sessions.php?page=/var/lib/php/sessions/sess_<PHPSESSID>
   ```

The injected `phpinfo()` call executed, confirming full code execution via session poisoning.

**Evidence:**
- `screenshots/12-session-cookie-phpinfo-injection.png` — PHP payload injected via the `page` parameter, `PHPSESSID` visible in DevTools Storage
- `screenshots/13-session-file-inclusion-payload.png` — pointing `page` at the session file path
- `screenshots/14-session-poisoning-rce-result.png` — resulting `phpinfo()` output confirming RCE (PHP 7.4.3, Apache 2.0 Handler)

---

## 6. LFI → RCE via Log Poisoning (attempted)

Log poisoning follows the same principle as session poisoning, but targets the web server's own access log instead of a session file: inject PHP code into a request the server will log (e.g. via a raw request sent with Netcat), then use the LFI to `include()` the log file itself (commonly `/var/log/apache2/access.log`), causing the logged payload to execute.

**Attempted injection via Netcat:**
```
$ nc 10.130.179.87 80
<?php echo phpinfo(); ?>
```

The malformed raw request returned an HTTP `400 Bad Request` rather than being logged as a normal entry — Apache rejected the request before it reached the point of being appended to the access log in an exploitable form, showing this technique is sensitive to exactly how the payload is delivered (a well-formed request with the payload in the User-Agent or Referer header is typically more reliable than a bare Netcat line).

Separately, the application's LFI was confirmed capable of including the log file itself:
```
http://10.130.179.87/playground.php?page=/var/log/apache2/access.log
```
which successfully returned the raw Apache access log content, confirming the include path works — the remaining piece is getting a well-formed payload logged.

**Evidence:**
- `screenshots/15-netcat-log-poisoning-attempt.png` — raw Netcat injection attempt, resulting `400 Bad Request`
- `screenshots/16-access-log-inclusion.png` — successful inclusion of `/var/log/apache2/access.log` via the LFI parameter

---

## Root Cause (across all of the above)

Every technique in this room traces back to the same core issue: **unsanitized user input reaching a filesystem `include()` call**, combined with defences that check the input's *text* rather than what it *resolves to* or *executes as*:

- A prefix/blacklist check inspects the string, not the final resolved path (base directory breakout).
- `php://filter` and other stream wrappers are treated the same as ordinary file paths by `include()`, so any filter chain the application allows is fair game.
- Anywhere attacker input is persisted server-side (session data, log files) and later reachable via the same `include()` sink becomes a code-execution primitive, not just a file-disclosure one.

## Remediation

- Avoid passing user input to `include()`/`require()` entirely — map identifiers to an allowlisted set of files server-side instead.
- If dynamic inclusion is unavoidable: canonicalize the resolved path and verify it stays within an approved base directory **after** resolution, not by pattern-matching the raw input.
- Disable dangerous PHP stream wrappers (`allow_url_include = Off`, restrict `php://filter` usage) where dynamic inclusion is required.
- Store session data outside any web-servable or includable path, and ensure log files are similarly outside the application's includable directory tree.
- Apply least-privilege file permissions so the web server process can't read sensitive files like `/etc/passwd` even if a traversal succeeds.

---

## Key Takeaway

File inclusion vulnerabilities aren't just about reading `/etc/passwd` — the same root cause (unsanitized input reaching an `include()`/`require()` call) escalates cleanly to full RCE the moment there's *any* place attacker-controlled data ends up stored server-side and reachable by that same include sink: a session file, a log file, or a stream-wrapper-decoded payload. Defending only against `../` patterns misses all of it.

---

## References

- TryHackMe — [File Inclusion, Path Traversal](https://tryhackme.com/room/fileinc) (Premium room)
- [PHP Manual — Supported Protocols and Wrappers](https://www.php.net/manual/en/wrappers.php)
- CWE-22: Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal')
- CWE-98: Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion')
