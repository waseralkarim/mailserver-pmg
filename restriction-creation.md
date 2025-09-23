# iRedMail Postfix Sender Restriction with PMG Bypass

---

To restrict sending email only from **authorized email addresses**, while allowing **trusted relays (like PMG)** to send any address.

---

## Services

- **Postfix (iRedMail backend)**
- **Proxmox Mail Gateway (PMG)** acts as a trusted relay

---

## Configuration Steps

---

### 1. Modify `/etc/postfix/main.cf`

Update the `smtpd_sender_restrictions` directive:

```bash
smtpd_sender_restrictions =
    check_client_access cidr:/etc/postfix/whitelist_clients.cidr,
    check_sender_access hash:/etc/postfix/sender_access,
    reject_non_fqdn_sender,
    reject_unknown_sender_domain,
    reject
```

### Explanation:

| Rule | Purpose |
| --- | --- |
| `check_client_access` | Bypass checks for trusted IPs (PMG) |
| `check_sender_access` | Allow or reject based on email addresses |
| `reject_non_fqdn_sender` | Reject invalid sender formats |
| `reject_unknown_sender_domain` | Reject unresolvable domains |
| `reject` | Block everything else |

---

### 2. Create `sender_access` File

```bash
sudo nano /etc/postfix/sender_access
```

Add only allowed sender addresses:

```
test3@example.com OK
test4@example.com OK
test5@example.com OK
DEFAULT REJECT
```

Then compile the map:

```bash
sudo postmap /etc/postfix/sender_access
```

---

### 3. Create `whitelist_clients.cidr` File

```bash
sudo nano /etc/postfix/whitelist_clients.cidr
```

Add trusted client IPs (like PMG public IP):

```
103.191.179.98 OK
```

No need to compile this file — `.cidr` format is read directly.

---

### 4. Reload Postfix

```bash
sudo postfix reload
```

---

## Testing the Setup

| Source | Sender Email | Expected Result |
| --- | --- | --- |
| PMG (whitelisted IP) | any sender |   Allowed |
| Roundcube or SMTP | `test1@example.com` |   Allowed |
| Roundcube or SMTP | `random@example.com` |   Rejected |

Check logs with:

```bash
tail -f /var/log/mail.log
```

Look for messages like:

```
NOQUEUE: reject: RCPT from ...: 553 5.7.1 Sender address rejected: not allowed
```

---

## To Add New Senders in Future

1. Edit `/etc/postfix/sender_access` and add the new sender:
    
    ```
    newuser@example.com OK
    ```
    
2. Recompile the file:
    
    ```
    sudo postmap /etc/postfix/sender_access
    ```
    
3. Reload Postfix:
    
    ```
    sudo postfix reload
    ```
---

## Notes

- PMG bypass is IP-based. If PMG’s IP changes, update the CIDR file.
- You can chain this with submission port (587) restrictions if needed.

### **Optional Note: When to Edit `master.cf` for Submission Rules**

If you want to **apply different sender restrictions** specifically for mail submitted via **port 587** (ex: from Roundcube webmail or external mail clients), you can customize the `submission` service in `/etc/postfix/master.cf`:

```
submission inet n       -       y       -       -       smtpd
  -o syslog_name=postfix/submission
  -o smtpd_tls_security_level=encrypt
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_tls_auth_only=yes
  -o local_header_rewrite_clients=static:all
  -o smtpd_sender_restrictions=check_sender_access hash:/etc/postfix/sender_access, reject
  -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
  -o milter_macro_daemon_name=ORIGINATING
```

This is only necessary if:

- You want **tighter or different rules** for submission (587) than what you already defined globally in `main.cf`
- You want to **restrict specific users or domains from sending** via submission but still allow incoming mail or relay from other systems like PMG

**Important:** If you don’t need separate submission rules, your current `main.cf` configuration is sufficient and editing `master.cf` is not required.
