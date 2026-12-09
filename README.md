<div align="center">

# 🗂️ Python-FileSharing

**A tiny Flask file-sharing API that stores `.txt` files under caller-chosen names, serves them back as raw text, and spills overflow uploads to peer nodes when its own disk is full.**

Two scripts, one shared contract: `main.py` is the control node; `node.py` is a storage peer. Flask + `psutil` + `requests`, no database, no build step, no frontend framework.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-API-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![psutil](https://img.shields.io/badge/psutil-disk%20telemetry-2C8EBB?style=for-the-badge)](https://github.com/giampaolo/psutil)
[![REST API](https://img.shields.io/badge/REST-API-005571?style=for-the-badge&logo=json&logoColor=white)](#-usage--api-reference)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge)](LICENSE)
[![Snapshot](https://img.shields.io/badge/status-2023%20snapshot-lightgrey?style=for-the-badge)](#-license)

[Features](#-features) · [Architecture](#-architecture) · [Project Structure](#-project-structure) · [Install](#-requirements--installation) · [API](#-usage--api-reference) · [Security](#-security-considerations) · [License](#-license)

</div>

---

> **Status: snapshot from April 2023.** The last commit is `c08b255` (2023-04-08) and the repository has not changed since. `main.py` ships with the placeholder password `YOURPASSHERE` and node entries `NODE`; `node.py` ships with `CONTROLHOST`. Both bind port 80. The service starts as shipped, but a deployment that keeps those placeholders is effectively public — see [Requirements & Installation](#-requirements--installation).

---

## 📑 Table of Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Requirements & Installation](#-requirements--installation)
- [Usage & API Reference](#-usage--api-reference)
- [Security considerations](#-security-considerations)
- [License](#-license)

---

## ✨ Features

| Capability | Route / switch | Behaviour |
| :-- | :-- | :-- |
| **Upload a text file** | `POST /load?filename=NAME` | Multipart field `file`; the uploaded filename must end in `.txt`; stored as `files/NAME.txt`, replacing an existing file of the same name. |
| **Download as text** | `GET /<filename>` | Returns the file body with `Content-Type: application/json`, although the body is plain text, not JSON. |
| **Peer-node overflow** | `nodes` list in `main.py` | When free disk space is below the upload size, the control node asks each peer `/status` and forwards the file to the first peer with room. |
| **Three independent locks** | `lock_get_file`, `lock_load_file`, `lock_status` | Each guarded route compares `?key=` against one hard-coded password. Defaults: downloads open, uploads locked, `/status` open. |
| **Per-IP rate limit** | `before_request` hook | 30 requests per 60 seconds per `request.remote_addr`; applies to every route, including `/` and `/favicon.ico`; state is in-process only. |
| **Disk telemetry** | `GET /status` | Free space in KiB (`int(usage.free / 1024)`). |
| **Flag discovery** | `GET /config` | Unauthenticated JSON with the three lock flags; `node.py` consumes it at startup. |
| **Landing page** | `GET /` | Static `templates/index.html`; it does not call the API and contains no upload form. |
| **CLI clients** | `API/send_to_server.py`, `API/getcontent.py` | Interactive `requests` scripts for upload and read. The uploader no longer matches the server contract — see [CLI clients](#cli-clients). |

All state lives in module-level variables: a restart resets the rate-limit history, and a storage node re-reads its lock flags from the control node only at startup.

---

## 🏗️ Architecture

Two roles share almost the same Flask application. The control node owns the public entry point, the password and the peer list; a storage node knows only how to fetch its lock flags from the control node and store files locally.

```mermaid
flowchart TD
    C["Client"] -->|"POST /load?filename=NAME + file"| F{"filename given?"}
    F -->|"no"| E1["400 Invalid filename"]
    F -->|"yes"| K{"lock_load_file and key != password?"}
    K -->|"yes"| E2["403 Access denied"]
    K -->|"no"| T{"uploaded name ends in .txt?"}
    T -->|"no"| E3["400 Invalid file"]
    T -->|"yes"| D["delete existing files/NAME.txt"]
    D --> S["measure upload KiB and free disk KiB"]
    S --> Q{"upload >= free?"}
    Q -->|"no"| SAVE["save files/NAME.txt"]
    SAVE --> L1["200 file_link: request scheme + host"]
    Q -->|"yes"| N{"peer free > upload?"}
    N -->|"yes"| FWD["POST peer /load with key and filename"]
    FWD --> L2["200 file_link: peer/NAME.txt"]
    N -->|"no"| X["no return path → Flask 500"]
```

```mermaid
flowchart TD
    C["Client"] -->|"GET /NAME.txt"| K{"lock_get_file and key != password?"}
    K -->|"yes"| E1["403 Access denied"]
    K -->|"no"| L{"files/NAME.txt exists?"}
    L -->|"yes"| R["200 raw text, Content-Type application/json"]
    L -->|"no"| P["GET each peer /NAME.txt with key"]
    P -->|"first HTTP 200"| R2["200 peer body, Content-Type application/json"]
    P -->|"none answers"| E2["404 File not found"]
```

Request flow, upload:

1. `POST /load?filename=NAME` arrives with a multipart field named `file`. A missing `filename` returns `400` before any lock check.
2. With `lock_load_file = True` (the default), `?key=` must equal `password`; otherwise `403`.
3. The upload is rejected with `400` unless the client-supplied filename ends in `.txt`.
4. The destination becomes `files/NAME.txt`; an existing file with that name is deleted first.
5. The body is measured in whole KiB and compared with free disk space in KiB.
6. If space is sufficient, the stream is rewound and saved locally; the response link is built from `request.scheme` and `request.host`.
7. If space is insufficient, each entry in `nodes` is asked for `/status` and the file is forwarded to the first peer reporting more free space than the upload size.
8. If no peer has room, the function has no return statement: Flask raises an internal server error (`500`).

Request flow, download:

1. `GET /NAME.txt` hits the catch-all `/<filename>` route. The name is used verbatim — no `.txt` suffix is added on download.
2. With `lock_get_file = True` the `?key=` must match; the default is `False`, so downloads are public.
3. A local file wins and is returned as text with the misleading `application/json` content type.
4. On a local miss, every peer is queried as `GET node/NAME.txt?key=password`; the first `200` body is returned.
5. When nothing is found, the response is `404 {"error": "File not found"}`.

### `main.py` versus `node.py`

| Aspect | `main.py` — control node | `node.py` — storage node |
| :-- | :-- | :-- |
| Public routes | `/`, `/favicon.ico`, `/<filename>`, `/load`, `/status`, `/config` | Same, minus `/config` |
| Peer awareness | `nodes = ["NODE", "NODE"]`; used on download miss and disk-full upload | None — never forwards anything |
| Lock flags | Module constants in source | Fetched once at import from `CONTROLHOST/config` |
| Password | `YOURPASSHERE` | `YOURPASSHERE`, a separate literal |
| Startup | Always starts | Unhandled `requests` error if the control host is unreachable (the fetch has no timeout) |
| Disk-full upload | Tries peers, then fails with `500` | Returns `400 Not enough free space on disk` |
| Bind address | `0.0.0.0:80` | `0.0.0.0:80` |

Both processes create a `files/` directory next to the working directory at import time if it does not exist.

---

## 📂 Project Structure

```text
Python-FileSharing/
├── main.py                # Flask control node: upload, download, peer overflow
├── node.py                # Flask storage node: local files, locks from CONTROLHOST
├── API/
│   ├── send_to_server.py  # interactive CLI uploader (requests)
│   └── getcontent.py      # interactive CLI reader (requests)
├── templates/
│   └── index.html         # static Russian-language landing page, served at GET /
├── static/
│   └── favicon.ico        # 256×256 Windows icon served at /favicon.ico
├── requirements.txt       # Flask, psutil, requests — all unpinned
├── LICENSE                # GNU GPL v3 text
├── .gitignore             # standard Python ignores
└── README.md
```

`files/` is not in the tree because it is created at runtime; it is also missing from `.gitignore`, so an upload directory inside the checkout appears in `git status`.

### Landing page

`templates/index.html` renders, but it is decoration rather than an interface: a static Russian page titled `API для FileShare` with a hero background hot-linked from `tailwindcss.com` and two method screenshots hot-linked from `github.com/X1ag/DDCRYPTO`. It has no form, no JavaScript and no API calls, so the "methods" shown in the screenshots cannot be exercised from the page.

---

## ⚙️ Requirements & Installation

| Requirement | Detail |
| :-- | :-- |
| **Python 3** | No version is pinned anywhere; f-strings require 3.6+, and `pip` resolves whatever dependency versions are current at install time. |
| **Dependencies** | `Flask`, `psutil`, `requests` — `requirements.txt` has no version constraints. |
| **Privileges** | Both scripts call `app.run(host="0.0.0.0", port=80)`, so the process needs root or `CAP_NET_BIND_SERVICE` to bind port 80. |
| **Filesystem** | Write access to the working directory; `files/` is created relative to it. |
| **Peers** | Optional. Each entry in `main.py`'s `nodes` list must be a reachable base URL such as `http://10.0.0.2` (no trailing slash, since the code appends `/...`). |

### Setup

```bash
git clone https://github.com/4q4r/Python-FileSharing.git
cd Python-FileSharing
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Configure

1. In `main.py`, replace the password literal with a real secret and fill the node list:
   ```python
   nodes = ["http://10.0.0.2", "http://10.0.0.3"]
   password = r"YOURPASSHERE"
   ```
2. In `node.py`, set the control host and the same password:
   ```python
   control_host = "http://10.0.0.1"
   password = r"YOURPASSHERE"
   ```
3. Decide the lock defaults before exposing the service. `lock_load_file = True` protects uploads; `lock_get_file = False` leaves downloads open; `lock_status = False` leaves disk telemetry open. A node inherits all three from `/config` at startup.

### Run

```bash
# control node
python3 main.py

# on every storage peer
python3 node.py
```

Start the control node before its peers: `node.py` fetches `/config` during import and fails if the request is refused.

To run on an unprivileged port for a quick test, change the `app.run(...)` call in the script you start; nothing in the repository reads the port from configuration or the environment.

---

## 🚀 Usage & API Reference

### Endpoints

| Method | Path | Key required? | Request | Success response |
| :-- | :-- | :-- | :-- | :-- |
| `HEAD` | `/` | No | — | `200`, JSON body `{"message": "Hello, world"}` (body suppressed by the method) |
| `GET` | `/` | No | — | `200`, `templates/index.html` |
| `GET` | `/favicon.ico` | No | — | `200`, `static/favicon.ico` |
| `GET` | `/<filename>` | Only when `lock_get_file = True` | Optional `?key=` | `200`, raw file text with `Content-Type: application/json` |
| `POST` | `/load?filename=NAME` | Only when `lock_load_file = True` | Multipart `file` ending in `.txt`; optional `?key=` | `200`, `{"file_link": "http://HOST/NAME.txt"}` |
| `GET` | `/status` | Only when `lock_status = True` | Optional `?key=` | `200`, `{"free_space": <KiB int>}` |
| `GET` | `/config` | No | — | `200`, `{"lock_get_file": bool, "lock_load_file": bool, "lock_status": bool}` |

### Error envelopes

| Status | Body | Raised when |
| :-- | :-- | :-- |
| `400` | `{"error": "Invalid filename"}` | `POST /load` without the `filename` query parameter |
| `400` | `{"error": "Invalid file"}` | Missing multipart `file`, or its filename does not end in `.txt` |
| `400` | `{"error": "Not enough free space on disk"}` | `node.py` receives an upload larger than its free space |
| `403` | `{"error": "Access denied"}` | The relevant lock is on and `?key=` does not match the password |
| `404` | `{"error": "File not found"}` | The file is absent locally and on every peer |
| `429` | `{"error": "Too many requests"}` | A 30-request window fills within 60 seconds for one address |
| `500` | Flask default HTML | Disk full and no peer accepted the upload (`main.py` has no return on that path) |

### Upload

```bash
curl -X POST "http://SERVER/load?filename=notes&key=YOURPASSHERE" \
     -F "file=@notes.txt"
```

```json
{"file_link": "http://SERVER/notes.txt"}
```

The stored name is always `<filename>.txt`, ignoring the client-side basename except for the `.txt` check. Uploading the same name again replaces the file.

### Download

```bash
curl "http://SERVER/notes.txt?key=YOURPASSHERE"
```

The response body is the file's text, not JSON, even though the content type says `application/json`.

### Status and configuration

```bash
curl "http://SERVER/status"
# {"free_space": 18453216}

curl "http://SERVER/config"
# {"lock_get_file": false, "lock_load_file": true, "lock_status": false}
```

`free_space` is in kibibytes. `/config` is never authenticated and discloses which routes are locked.

### CLI clients

Both scripts prompt for the server URL and use `requests` directly.

```bash
python3 API/send_to_server.py
python3 API/getcontent.py
```

Two mismatches with the current server are worth knowing before use:

- **Uploader:** `send_to_server.py` posts to `/load` without the `filename` parameter that `main.py` now requires, so the server answers `400 Invalid filename`.
- **Uploader result handling:** after a successful upload it evaluates `response['error']`, but a success payload contains only `file_link`, so the script raises `KeyError` instead of printing the link.

`getcontent.py` is consistent with the API: it reads `/config`, prompts for the password only when `lock_get_file` is true, and prints the response text.

---

## 🔒 Security considerations

This is a 2023 prototype, not a hardened service. The list below is what the code actually does, not what a file-sharing API should do.

- **Downloads are public by default.** `lock_get_file = False`, so anyone who can reach the server can read any stored file by name. Turning the lock on adds one shared password, not per-file authorization.
- **The password is a source literal and travels in the URL.** It is compared against the `?key=` query parameter, so it appears in proxy logs, browser history and shell history. The shipped value is the placeholder `YOURPASSHERE`, which is public knowledge once the repository is read.
- **Uploads can write outside `files/`.** `filename` is taken from the query string and joined without sanitization: `filename=../../x` produces `files/../../x.txt`, and an absolute value such as `filename=/tmp/x` discards the `files/` prefix entirely. Only the `.txt` suffix is appended. The upload key limits who can do this, but does not prevent it.
- **There is no upload size limit.** Flask's `MAX_CONTENT_LENGTH` is not set; the handler reads the entire body into one `bytes` object to measure it, so a large upload is fully materialized before the disk-space check runs. The check itself is approximate (integer KiB, evaluated before saving).
- **Only the filename extension is validated.** Nothing inspects the content; any bytes named `*.txt` are accepted and later returned as text.
- **Names are the only secret.** There is no directory listing, but there is also no expiry, no deletion endpoint and no access control per file — guessable names are readable while downloads are open.
- **Rate limiting is per-process and coarse.** 30 requests per 60 seconds keyed on `request.remote_addr`; it resets on restart, is not shared between workers, and collapses all clients behind a reverse proxy into one bucket.
- **Traffic is plain HTTP on port 80.** No TLS is configured in either script, so the shared password and file contents cross the network in clear text.
- **Peers trust the control host implicitly.** `node.py` fetches its lock flags from `CONTROLHOST/config` over unauthenticated HTTP at import and accepts the same static password; whoever can answer that URL controls the node's locks.
- **Disk-full forwarding sends an empty file.** `main.py` reads the upload stream to EOF to compute its size and then forwards the same stream without rewinding. In an isolated check, the prepared multipart body contained no payload, so a peer saves a 0-byte file and still returns `200`.
- **A full disk with no roomy peer ends in a 500.** The handler falls through without returning a response instead of reporting `507` or a JSON error.

Deploy behind TLS and an authenticating reverse proxy, replace both password literals, keep `lock_load_file` on, and treat `files/` as publicly readable data before putting anything sensitive in it.

---

## 🧾 License

GPL-3.0 — see [LICENSE](LICENSE).

`LICENSE` is the stock GNU GPL v3 text; the `<year> <name of author>` placeholders in the "How to Apply" appendix are unfilled, so no project-specific copyright line is recorded in the file. The bundled landing page credits X1ag and DeCoded, and the 21 commits in this repository (2023-03-26 → 2023-04-08) are authored by `httpshotmaker`.

There is no warranty, as stated by the license.
