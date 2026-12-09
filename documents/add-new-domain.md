# Add a New Domain for a Local Service

Step-by-step guide to publish a local service (for example `http://192.168.0.164:8765`)
on its own HTTPS domain (for example `https://ai-rig.samiksha.ai`) through the reverse
proxy on **192.168.0.105**.

For how the proxy works in general, see [reverse-proxy-guide.md](reverse-proxy-guide.md).

---

## How it works (in 30 seconds)

```
Browser ── https://NEW-DOMAIN ──► 103.174.244.121:443 (FortiGate)
                                   │
                                   ▼
                     192.168.0.105:443  nginx-reverseproxy
                     (decrypts with the Let's Encrypt certificate,
                      picks the site by domain name)
                                   │
                                   ▼
                     your local service, e.g. http://192.168.0.164:8765
```

For each new domain you change **four things**, all on 192.168.0.105:

| # | What | Where | Why |
|---|---|---|---|
| 1 | Port-80 domain list | `/opt/trinetra/local-node/.env` and its `nginx.conf` | Let's Encrypt checks the domain over port 80, and trinetra-nginx owns port 80 |
| 2 | TLS certificate | `/etc/letsencrypt/live/compass.samiksha.ai/` | One shared certificate covers every domain |
| 3 | Site file | `/etc/nginx-reverseproxy/conf.d/<name>.conf` | Tells the proxy where to send the domain's traffic |
| 4 | SNI map line | `/etc/nginx-reverseproxy/stream.d/tls-443.conf` | Optional, documents the domain in the 443 router |

You do **not** need to change the FortiGate or ufw. Port 443 is already forwarded to the
proxy, and the proxy can already reach LAN services.

---

## Before you start

- [ ] **DNS:** an `A` record for the new domain points to **`103.174.244.121`**. Set this at
      the DNS provider for `samiksha.ai`. It can take a few minutes to appear.
- [ ] **The service is running** and you know its address, for example `http://192.168.0.164:8765`.
- [ ] **You can run `sudo`** on 192.168.0.105.
- [ ] **The proxy is running:** `systemctl is-active nginx-reverseproxy` prints `active`.

> **Run every command in `bash`.** Type `bash` first and press Enter. The login shell on this
> server is zsh, which treats some of the lines below differently, and certbot would then
> get a broken domain list. Do the whole guide in **one terminal**, because later steps
> use variables set in Step 0.

---

## Step 0: Set your values

Change the first three lines, then paste the whole block:

```bash
bash                                          # skip if you are already in bash

DOMAIN=ai-rig.samiksha.ai                     # the new public domain
BACKEND=http://192.168.0.164:8765             # where the service runs (http:// or https://)
NAME=ai-rig                                   # short name for the config file (letters, digits, -)

TS=$(date +%Y%m%d-%H%M%S)                     # timestamp for backup copies
CERT=/etc/letsencrypt/live/compass.samiksha.ai
TRN=/opt/trinetra/local-node

# Every domain the proxy serves, plus the new one. Taken from the current
# certificate and the existing site files, so no existing domain gets dropped.
ALL=$( { sudo openssl x509 -in $CERT/cert.pem -noout -ext subjectAltName | grep -o 'DNS:[^,]*' | cut -d: -f2
         grep -h '^\s*server_name' /etc/nginx-reverseproxy/conf.d/*.conf | sed 's/server_name//; s/;//' | tr ' ' '\n'
         echo "$DOMAIN"; } | grep -E '^[A-Za-z0-9.-]+\.[A-Za-z]+$' | sort -u | paste -sd' ')

echo "New domain : $DOMAIN -> $BACKEND"
echo "All domains: $ALL"
```

**Check:** `All domains` lists every existing domain **and** the new one. If one is
missing, stop and find out why before you continue.

---

## Step 1: Check DNS and the service

```bash
dig +short $DOMAIN A @1.1.1.1                     # expect: 103.174.244.121
curl -s -o /dev/null -w '%{http_code}\n' -k $BACKEND/   # expect: 200 (or 301/302/401: anything but 000)
```

| Result | Meaning |
|---|---|
| `dig` prints nothing or another IP | DNS isn't ready. Fix the `A` record and wait. |
| `curl` prints `000` | The proxy can't reach the service. Check it is running and listening on that IP and port, not only on `127.0.0.1`, and that the service machine's firewall allows 192.168.0.105. |

---

## Step 2: Let Let's Encrypt reach the domain on port 80

Let's Encrypt proves you own the domain by fetching a file over `http://<domain>/` (port 80).
Port 80 on this server belongs to **trinetra-nginx**, which only answers for the domains in
its list. Add the new domain to that list.

### 2a. Back up both files

```bash
sudo cp -a $TRN/.env $TRN/.env.bak-$TS
sudo cp -a $TRN/system/nginx/nginx.conf $TRN/system/nginx/nginx.conf.bak-$TS
```

### 2b. Update `.env` (makes it survive Trinetra reinstalls)

```bash
sudo sed -i "s/^PUBLIC_HTTPS_DOMAINS=.*/PUBLIC_HTTPS_DOMAINS=${ALL// /,}/" $TRN/.env
sudo grep '^PUBLIC_HTTPS_DOMAINS=' $TRN/.env      # check: all domains, comma-separated
```

### 2c. Update the live `nginx.conf`

First see whether the port-80 block exists:

```bash
sudo grep -n -A1 'listen 80;' $TRN/system/nginx/nginx.conf
```

**If it prints a `listen 80;` line followed by a `server_name` line**, replace that line:

```bash
sudo sed -i "/^ *listen 80;$/{n;s/^\( *server_name\).*/\1 $ALL;/}" $TRN/system/nginx/nginx.conf
sudo grep -n -A1 'listen 80;' $TRN/system/nginx/nginx.conf     # check: new domain is listed
```

**If it prints nothing**, the block is missing. A Trinetra redeploy can remove it. Print the
block with your domains filled in:

```bash
cat <<EOF

    server {
        listen 80;
        server_name $ALL;

        location ^~ /.well-known/acme-challenge/ {
            root /var/www/letsencrypt;
            default_type text/plain;
            try_files \$uri =404;
        }

        location / {
            return 301 https://\$host\$request_uri;
        }
    }
EOF
```

Then open the file with `sudo nano $TRN/system/nginx/nginx.conf`. Press `Alt+/` to jump to
the end and paste the block **just above the very last `}`** in the file. Save with
`Ctrl+O`, Enter, and exit with `Ctrl+X`.

### 2d. Test, reload, and prove it works

```bash
sudo nginx -t -c $TRN/system/nginx/nginx.conf          # must say "test is successful"
sudo systemctl reload trinetra-nginx

echo ok | sudo tee /var/www/letsencrypt/.well-known/acme-challenge/probe > /dev/null
curl -s --resolve $DOMAIN:80:192.168.0.105 http://$DOMAIN/.well-known/acme-challenge/probe   # expect: ok
sudo rm /var/www/letsencrypt/.well-known/acme-challenge/probe
```

**Don't continue until this prints `ok`.** If you get a `301` page instead, the `listen 80;`
block is missing or doesn't contain the domain. Repeat 2c.

---

## Step 3: Add the domain to the certificate

All domains share one certificate. `certbot` **replaces** the domain list, so it must get
every domain, not just the new one. `$ALL` from Step 0 already has them all.

```bash
D_ARGS=$(printf -- '-d %s ' $ALL)
echo $D_ARGS                                   # check: one "-d" before every domain

# 1) Dry run: talks to Let's Encrypt's test server and changes nothing
sudo certbot certonly --webroot -w /var/www/letsencrypt \
  --cert-name compass.samiksha.ai --key-type ecdsa $D_ARGS --dry-run
```

If the dry run ends with **"The dry run was successful"**, run it for real:

```bash
# 2) Real run. If it asks to update/expand the certificate, answer U or Y.
sudo certbot certonly --webroot -w /var/www/letsencrypt \
  --cert-name compass.samiksha.ai --key-type ecdsa $D_ARGS

# 3) Check: the new domain is listed and the expiry date is about 90 days away
sudo openssl x509 -in $CERT/cert.pem -noout -enddate -ext subjectAltName
```

The certbot deploy hook reloads the proxy automatically after the certificate changes.

> Let's Encrypt allows about 5 failed validations per domain per hour. If the real run
> fails, fix the cause with `--dry-run` before you try again.

---

## Step 4: Create the site file

Pick **one** of the two templates.

### Option A: the service speaks plain HTTP (most services)

Use this when `BACKEND` starts with `http://`. It supports WebSockets and long requests.

```bash
sudo tee /etc/nginx-reverseproxy/conf.d/$NAME.conf > /dev/null <<'EOF'
# __DOMAIN__ -> __BACKEND__
# TLS ends here (shared Let's Encrypt cert); the backend gets plain HTTP.
server {
    listen 127.0.0.1:10443 ssl proxy_protocol http2;
    server_name __DOMAIN__;

    ssl_certificate     /etc/letsencrypt/live/compass.samiksha.ai/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/compass.samiksha.ai/privkey.pem;

    # Largest upload allowed (nginx default is only 1 MB)
    client_max_body_size 100m;

    location / {
        proxy_pass __BACKEND__;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Long-lived WebSocket / streaming connections
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
EOF
sudo sed -i "s|__DOMAIN__|$DOMAIN|g; s|__BACKEND__|$BACKEND|g" /etc/nginx-reverseproxy/conf.d/$NAME.conf
cat /etc/nginx-reverseproxy/conf.d/$NAME.conf          # check: domain and backend filled in
```

### Option B: the service speaks HTTPS and only answers on its IP

Use this when `BACKEND` starts with `https://` and the service has its own (often
self-signed) certificate for its IP address, like MDM (`mdm.conf`). The proxy re-encrypts
to the service, sends `Host: <service IP>`, and rewrites redirects that point to the IP.

```bash
BACKEND_HOST=${BACKEND#https://}; BACKEND_HOST=${BACKEND_HOST%%/*}   # e.g. 192.168.0.99 or 192.168.0.99:8443

sudo tee /etc/nginx-reverseproxy/conf.d/$NAME.conf > /dev/null <<'EOF'
# __DOMAIN__ -> __BACKEND__ (re-encrypted; backend only serves its IP)
server {
    listen 127.0.0.1:10443 ssl proxy_protocol http2;
    server_name __DOMAIN__;

    ssl_certificate     /etc/letsencrypt/live/compass.samiksha.ai/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/compass.samiksha.ai/privkey.pem;

    client_max_body_size 100m;

    location / {
        proxy_pass __BACKEND__;
        proxy_http_version 1.1;

        proxy_set_header Host __BACKEND_HOST__;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Backend redirects to its own IP; keep the browser on the domain
        proxy_redirect https://__BACKEND_HOST__/ /;
        proxy_redirect http://__BACKEND_HOST__/ /;

        # Backend may advertise HTTP/3 (UDP 443), which isn't forwarded here
        proxy_hide_header Alt-Svc;
    }
}
EOF
sudo sed -i "s|__DOMAIN__|$DOMAIN|g; s|__BACKEND_HOST__|$BACKEND_HOST|g; s|__BACKEND__|$BACKEND|g" /etc/nginx-reverseproxy/conf.d/$NAME.conf
cat /etc/nginx-reverseproxy/conf.d/$NAME.conf
```

> The file name **must end in `.conf`**, or nginx ignores it. Copies named `*.bak` are
> ignored, which is how old versions are kept.

---

## Step 5: Add the domain to the 443 router (optional)

Unknown domains already go to the website side, so this line only documents the domain.
Add it so the router file lists every site:

```bash
sudo cp -a /etc/nginx-reverseproxy/stream.d/tls-443.conf /etc/nginx-reverseproxy/stream.d/tls-443.conf.bak-$TS
grep -q "^ *$DOMAIN " /etc/nginx-reverseproxy/stream.d/tls-443.conf || \
  sudo sed -i "/^ *\"\" *mcx;/i\    $(printf '%-24s' $DOMAIN) web;" /etc/nginx-reverseproxy/stream.d/tls-443.conf
sed -n '/^map/,/^}/p' /etc/nginx-reverseproxy/stream.d/tls-443.conf      # check: new line above ""  mcx;
```

---

## Step 6: Test, reload, verify

```bash
sudo nginx -t -c /etc/nginx-reverseproxy/nginx.conf      # must say "test is successful"
sudo systemctl reload nginx-reverseproxy                 # reload, NOT restart
```

> If `nginx -t` fails, **don't reload**. Read the file and line number in the error, fix
> it, and test again. The running proxy keeps working until you reload.

Check the new domain:

```bash
# Direct to the proxy (skips DNS and the FortiGate)
curl -s -o /dev/null -w '%{http_code} ssl_verify=%{ssl_verify_result}\n' \
  --resolve $DOMAIN:443:192.168.0.105 https://$DOMAIN/          # expect: 200 ssl_verify=0

# Full path through DNS and the FortiGate
curl -s -o /dev/null -w '%{http_code}\n' https://$DOMAIN/       # expect: 200

# Plain http should redirect to https
curl -sI http://$DOMAIN/ | head -2                              # expect: 301, Location: https://...
```

Check that every other domain still works, because the certificate changed:

```bash
for d in $ALL; do printf '%-28s ' $d; curl -s -o /dev/null -m 10 -w '%{http_code}\n' https://$d/; done
```

Finally, open `https://<your domain>` on a phone using **mobile data** (not office Wi-Fi).
This tests the real internet path.

> `200` is the usual answer, but `301`, `302` or `401` can also be fine if the app redirects
> to a login page. Anything in the 500s is a problem (see Troubleshooting).

---

## Step 7: Back up and record the change

```bash
cd ~/reverse-proxy/configs && ./backup.sh
```

Then update [reverse-proxy-guide.md](reverse-proxy-guide.md):
- **Section 1:** add the domain to the diagram and the *Backends* table.
- **Section 3:** add the new file to the file tree and to the table in 3.7a.
- **Section 3.9:** add the domain to the list of names on the certificate.
- **Section 7:** add a line to the change history with today's date.

Done.

---

## Variant: pass-through (the service has its own certificate)

Use this **instead of Steps 2–5** when the service handles HTTPS itself, with its own
certificates for the domain, and should get the connection unchanged on both 443 and 80.
Example: `admin.saarthi.samiksha.ai` and `tw.saarthi.samiksha.ai` → `192.168.0.117`
(see 3.7b in [reverse-proxy-guide.md](reverse-proxy-guide.md)).

Here the proxy never decrypts: it reads only the domain name. **Don't** add the domain to
the shared certificate or to `PUBLIC_HTTPS_DOMAINS`.

For a **new domain on 192.168.0.117**, you only add it in two places:

```bash
TS=$(date +%Y%m%d-%H%M%S)
NEW=new.saarthi.samiksha.ai      # the extra domain

# 443: add a map line pointing to the existing "saarthi" backend
sudo cp -a /etc/nginx-reverseproxy/stream.d/tls-443.conf /etc/nginx-reverseproxy/stream.d/tls-443.conf.bak-$TS
sudo sed -i "/^ *\"\" *mcx;/i\    $NEW    saarthi;" /etc/nginx-reverseproxy/stream.d/tls-443.conf

# 80: add the name to the server_name line
sudo sed -i "s/^\( *server_name .*\);/\1 $NEW;/" /etc/nginx-reverseproxy/port80.d/saarthi.conf
grep server_name /etc/nginx-reverseproxy/port80.d/saarthi.conf
```
Then run the test-and-reload block at the end of this section.

For a **different server**, for example `192.168.0.200`, create a new backend. Each
pass-through server needs its own free local port: `10445` is Saarthi, so use `10446`,
then `10447`, and so on. Check that the port is free with `ss -tln | grep 10446`.

```bash
TS=$(date +%Y%m%d-%H%M%S)
NAME=myapp                       # short name, also used as the backend name
DOMAIN=myapp.samiksha.ai
SERVER=192.168.0.200             # the server that has its own certificate
PORT=10446                       # next free local port

# 1. 443 router: send the domain to the new backend
sudo cp -a /etc/nginx-reverseproxy/stream.d/tls-443.conf /etc/nginx-reverseproxy/stream.d/tls-443.conf.bak-$TS
sudo sed -i "/^ *\"\" *mcx;/i\    $DOMAIN    $NAME;" /etc/nginx-reverseproxy/stream.d/tls-443.conf

# 2. Backend: strip the PROXY header, forward raw TLS to the server
sudo tee /etc/nginx-reverseproxy/stream.d/$NAME-passthrough.conf > /dev/null <<EOF
# $DOMAIN -> $SERVER:443 (TLS passthrough; the server has its own certificate)
upstream $NAME { server 127.0.0.1:$PORT; }

server {
    listen 127.0.0.1:$PORT proxy_protocol;
    proxy_pass $SERVER:443;
    access_log off;
}
EOF

# 3. Port 80 (handled by trinetra-nginx): forward plain http to the server
sudo tee /etc/nginx-reverseproxy/port80.d/$NAME.conf > /dev/null <<EOF
# Port 80 for $DOMAIN -> $SERVER:80 (loaded by trinetra-nginx)
server {
    listen 80;
    server_name $DOMAIN;
    client_max_body_size 100m;

    location / {
        proxy_pass http://$SERVER;
        proxy_http_version 1.1;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto http;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 3600s;
    }
}
EOF
cat /etc/nginx-reverseproxy/stream.d/$NAME-passthrough.conf /etc/nginx-reverseproxy/port80.d/$NAME.conf   # check values
```

**Test and reload both, in either case:**

```bash
# trinetra-nginx must include port80.d (a Trinetra redeploy removes this line)
TRN=/opt/trinetra/local-node/system/nginx/nginx.conf
sudo grep -q port80.d $TRN || { sudo cp -a $TRN $TRN.bak-$TS; sudo sed -i '$i\    include /etc/nginx-reverseproxy/port80.d/*.conf;' $TRN; }

sudo nginx -t -c /etc/nginx-reverseproxy/nginx.conf && sudo systemctl reload nginx-reverseproxy
sudo nginx -t -c $TRN && sudo systemctl reload trinetra-nginx
```

**Verify:** the certificate must come from the service, **not** `CN = compass.samiksha.ai`:

```bash
D=myapp.samiksha.ai
echo | openssl s_client -connect 192.168.0.105:443 -servername $D 2>/dev/null | openssl x509 -noout -subject -issuer -ext subjectAltName
curl -s -o /dev/null -w '%{http_code} ssl_verify=%{ssl_verify_result}\n' https://$D/
curl -sI http://$D/ | head -3
sudo grep "$D" /var/log/nginx-reverseproxy/stream.log | tail -3      # backend= should be the new name
```

| Symptom | Meaning |
|---|---|
| `curl: (35)` on 443 and `502 Bad Gateway` on 80 | Routing works, but the server refuses connections. Start its web server on 80/443, listening on its LAN IP, and check its firewall allows 192.168.0.105 |
| The certificate shown is `CN = compass.samiksha.ai` | The map line is missing or misspelled, so the domain went to `web`. Check `tls-443.conf`, test, reload |
| The service's own certbot fails | Port 80 isn't reaching it: check the `include` line in trinetra's nginx.conf and `curl -sI http://$D/` |

Then run Step 7 (backup and record).

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| **Every** domain is down | The proxy isn't running (it can fail at boot if the network is slow) | `systemctl status nginx-reverseproxy`; then `sudo systemctl reset-failed nginx-reverseproxy && sudo systemctl start nginx-reverseproxy` |
| certbot: `Invalid response ... 301` or `404` | Port 80 doesn't answer for the domain | Redo Step 2 until the `probe` test prints `ok` |
| certbot: `DNS problem: NXDOMAIN` | No DNS record yet | Fix DNS, check with `dig +short $DOMAIN A @1.1.1.1` |
| certbot: `Timeout during connect` | Port 80 isn't reachable from the internet | Check the FortiGate still forwards 80 to 192.168.0.105 |
| Browser: *Your connection is not private* / `ERR_CERT_COMMON_NAME_INVALID` | Domain isn't on the certificate, or the proxy wasn't reloaded | Check Step 3's `openssl` output; run `sudo systemctl reload nginx-reverseproxy` |
| You get the **"Welcome to nginx!"** page | No site file matches the domain (typo in `server_name`, file not ending in `.conf`, or not reloaded) | `grep -rn "$DOMAIN" /etc/nginx-reverseproxy/conf.d/`, fix, test, reload |
| **502 Bad Gateway** | The proxy can't reach the service | `curl -v $BACKEND/` from 192.168.0.105; `sudo tail -20 /var/log/nginx-reverseproxy/error.log` (look for `connect() failed`) |
| **504 Gateway Timeout** | The service is too slow to answer | Make the service faster, or raise `proxy_read_timeout` |
| **413 Request Entity Too Large** | Upload bigger than `client_max_body_size` | Raise it in the site file, test, reload |
| Page loads, but links/redirects go to `http://192.168.0.x:port` | The app builds URLs from its own address | Add `proxy_redirect http://<ip:port>/ /;` to the site file, and/or set the app's public/base URL to `https://<domain>`. Python/uvicorn apps: start with `--proxy-headers --forwarded-allow-ips=192.168.0.105` |
| Page is blank or CSS/JS is missing, *mixed content* in the browser console | The app serves `http://` asset links | Same as above: make the app trust `X-Forwarded-Proto` or set its base URL to https |
| WebSocket / live updates don't work | Usually the app, since the templates already pass the WebSocket headers | Check the browser console; check the app's allowed origins / CORS for `https://<domain>` |
| Works with `--resolve` but not from outside | DNS or FortiGate issue | `dig` the domain; test from mobile data; see FortiGate notes in the main guide (3.11) |

Useful logs:

```bash
sudo tail -f /var/log/nginx-reverseproxy/stream.log    # every 443 connection: client, domain (SNI), status
sudo tail -f /var/log/nginx-reverseproxy/access.log    # HTTP requests
sudo tail -f /var/log/nginx-reverseproxy/error.log     # errors (502s, config problems)
```

---

## Undo (roll back a new domain)

```bash
sudo mv /etc/nginx-reverseproxy/conf.d/$NAME.conf /etc/nginx-reverseproxy/conf.d/$NAME.conf.removed-$TS
sudo cp -a /etc/nginx-reverseproxy/stream.d/tls-443.conf.bak-$TS /etc/nginx-reverseproxy/stream.d/tls-443.conf
sudo nginx -t -c /etc/nginx-reverseproxy/nginx.conf && sudo systemctl reload nginx-reverseproxy
```

Leaving the domain on the certificate and in the port-80 list is harmless. To remove it
completely, take it out of `PUBLIC_HTTPS_DOMAINS` and the `listen 80;` `server_name` line
(Step 2), and rerun Step 3 with a list that **leaves the domain out**.
In bash, `ALL=$(echo $ALL | tr ' ' '\n' | grep -vx "$DOMAIN" | paste -sd' ')` removes it from the list first.

---

## Quick checklist

```
[ ] DNS A record -> 103.174.244.121           dig +short $DOMAIN A @1.1.1.1
[ ] Service reachable from 192.168.0.105      curl $BACKEND/
[ ] Port 80 list updated (.env + nginx.conf)  probe test prints "ok"
[ ] Certificate includes the domain           openssl x509 ... -ext subjectAltName
[ ] conf.d/<name>.conf created                cat the file, values filled in
[ ] tls-443.conf map line (optional)
[ ] nginx -t OK, reloaded                     curl https://$DOMAIN/ -> 200
[ ] Other domains still 200
[ ] Tested from mobile data
[ ] ./backup.sh run, reverse-proxy-guide.md updated
```
