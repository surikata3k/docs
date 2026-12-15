---
description: "Log in to Ubuntu Desktop with OpenLDAP users using SSSD."
---

# Ubuntu Desktop 26 login with OpenLDAP

How to make an Ubuntu Desktop machine log in with users stored on an OpenLDAP server, using SSSD.

| Role | Values used in this guide |
|---|---|
| LDAP server | `192.168.50.10` · admin `cn=admin,dc=urm,dc=local` · password `123456` |
| Client | Ubuntu Desktop `192.168.50.11` |
| LDAP user | `nom_alumne` · password `123456` |

!!! warning "Lab only"
    The password `123456` and authentication without TLS are only acceptable in a lab.
    In production, use strong passwords and enable StartTLS or LDAPS.

## Part A: on the server (192.168.50.10)

### 1. Check that LDAP is running

```bash
sudo ss -tlnp | grep 389       # slapd should be listening on port 389
sudo ufw status                # if it says "active":
sudo ufw allow 389/tcp
```

### 2. Create the user `nom_alumne`

Create the file with `nano usuaris.ldif`:

```ldif
dn: ou=people,dc=urm,dc=local
objectClass: organizationalUnit
ou: people

dn: ou=groups,dc=urm,dc=local
objectClass: organizationalUnit
ou: groups

dn: cn=alumnes,ou=groups,dc=urm,dc=local
objectClass: posixGroup
cn: alumnes
gidNumber: 10000
memberUid: nom_alumne

dn: uid=nom_alumne,ou=people,dc=urm,dc=local
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
uid: nom_alumne
cn: Nom Alumne
sn: Alumne
uidNumber: 10001
gidNumber: 10000
homeDirectory: /home/nom_alumne
loginShell: /bin/bash
```

The POSIX attributes (`uidNumber`, `gidNumber`, `homeDirectory`, `loginShell`) are what let the user log in to Linux.

Add the entries:

```bash
ldapadd -x -D "cn=admin,dc=urm,dc=local" -W -f usuaris.ldif
```

When it asks for **Enter LDAP Password**, type the admin password (`123456`).

!!! note
    If you get `Already exists (68)`, that entry was already there. Remove its block from the file and run the command again.

### 3. Set the user's password

```bash
ldappasswd -x -D "cn=admin,dc=urm,dc=local" -W -S "uid=nom_alumne,ou=people,dc=urm,dc=local"
```

It asks for three passwords, in this order:

1. **New password**: `123456` (the user's)
2. **Re-enter new password**: `123456`
3. **Enter LDAP Password**: `123456` (the admin's)

Using `-S` instead of `-s 123456` keeps the password out of the shell history.

### 4. Check the password works

```bash
ldapwhoami -x -D "uid=nom_alumne,ou=people,dc=urm,dc=local" -W
```

Type `123456`. It should answer `dn:uid=nom_alumne,ou=people,dc=urm,dc=local`.

## Part B: on the client (192.168.50.11)

### 5. Install the packages

```bash
sudo apt update
sudo apt install -y sssd-ldap libnss-sss libpam-sss ldap-utils
```

### 6. Check the client can reach the server

```bash
ldapsearch -x -H ldap://192.168.50.10 -b "dc=urm,dc=local" "(uid=nom_alumne)"
```

It should show the user's entry. If it doesn't, check the network and the server firewall (step 1).

### 7. Configure SSSD

Open the file with `sudo nano /etc/sssd/sssd.conf` and paste:

```ini
[sssd]
services = nss, pam
domains = urm.local

[domain/urm.local]
id_provider = ldap
auth_provider = ldap
chpass_provider = ldap
ldap_uri = ldap://192.168.50.10
ldap_search_base = dc=urm,dc=local
ldap_user_search_base = ou=people,dc=urm,dc=local
ldap_group_search_base = ou=groups,dc=urm,dc=local
ldap_schema = rfc2307
cache_credentials = true
enumerate = false

# Lab only: allow authentication without TLS
ldap_id_use_start_tls = false
ldap_auth_disable_tls_never_use_in_production = true
```

SSSD won't start unless the file is owned by root with mode `600`:

```bash
sudo chown root:root /etc/sssd/sssd.conf
sudo chmod 600 /etc/sssd/sssd.conf
sudo systemctl enable --now sssd
sudo systemctl restart sssd
```

### 8. Create home directories automatically

```bash
sudo pam-auth-update --enable mkhomedir
```

### 9. Test from the terminal

```bash
getent passwd nom_alumne   # nom_alumne:*:10001:10000:Nom Alumne:/home/nom_alumne:/bin/bash
id nom_alumne              # uid=10001(nom_alumne) gid=10000(alumnes)
su - nom_alumne            # password: 123456
```

If `su - nom_alumne` logs you in and creates `/home/nom_alumne`, it works. Type `exit` to leave.

### 10. Log in to the desktop

1. Reboot the client: `sudo reboot`.
2. On the login screen, click **Not listed?**.
3. Type `nom_alumne` and the password `123456`.

## Troubleshooting

| Problem | Fix |
|---|---|
| `getent passwd nom_alumne` returns nothing | `sudo systemctl status sssd` and `sudo sssctl domain-status urm.local` |
| SSSD doesn't start | Check `sssd.conf` has mode `600`, then `journalctl -u sssd -e` |
| The user exists but the password fails | Check step 4 on the server, and that `ldap_auth_disable_tls_never_use_in_production` is in `sssd.conf` |
| LDAP changes don't show on the client | `sudo sss_cache -E && sudo systemctl restart sssd` |
| There is a local `nom_alumne` on the client | `grep nom_alumne /etc/passwd`: a local user takes priority over the LDAP one |
| You need more detail | Add `debug_level = 6` to `[domain/urm.local]`, restart SSSD and read `/var/log/sssd/` |
