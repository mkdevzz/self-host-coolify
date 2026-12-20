<div align="center">

<!--
  Banner image: save your own copy as assets/coolify-banner.png (or .webp).
  Do not hotlink it from another site. Only use it if you have the right to
  (you made it, or its license allows it) and credit the source in "Credits".
  Official Coolify logos, if you prefer them: https://coolify.io/branding
-->
<a href="https://coolify.io">
  <img src="assets/coolify-banner.png" alt="Coolify" width="100%">
</a>

# Coolify Installation Guide

**A step-by-step tutorial to self-host [Coolify](https://coolify.io) on your own VPS.**

[![Coolify](https://img.shields.io/badge/Coolify-v4-6B16ED?style=for-the-badge)](https://coolify.io)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com)
[![License: MIT](https://img.shields.io/badge/Guide%20License-MIT-green?style=for-the-badge)](LICENSE)

Written by [**@mkdevzz**](https://github.com/mkdevzz)

</div>

> [!NOTE]
> This is an **unofficial, community-written guide**. It is not affiliated with, endorsed by, or sponsored by coolLabs Solutions Kft. or the Coolify project. For the authoritative instructions, always check the [official Coolify docs](https://coolify.io/docs).

---

## Table of Contents

- [What is Coolify?](#what-is-coolify)
- [Requirements](#requirements)
- [Before you start](#before-you-start)
- [Step 1: Connect to your server](#step-1-connect-to-your-server)
- [Step 2: Update the system](#step-2-update-the-system)
- [Step 3: Install Coolify](#step-3-install-coolify)
- [Step 4: Create your admin account](#step-4-create-your-admin-account)
- [Step 5: Back up your secrets](#step-5-back-up-your-secrets)
- [Step 6: Open the firewall ports](#step-6-open-the-firewall-ports)
- [Next steps](#next-steps)
- [Teams and users](#teams-and-users)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)
- [Licenses](#licenses)
- [Author](#author)

---

## What is Coolify?

Coolify is an open-source, self-hostable platform for deploying websites, databases, web applications and one-click services to your own server. It is often described as an alternative to Vercel, Heroku, Netlify and Railway.

Highlights:

- One-click databases, including **PostgreSQL**, MySQL, MariaDB, MongoDB and Redis
- Push-to-deploy from GitHub, GitLab, Bitbucket and Gitea
- Automatic free SSL certificates (Let's Encrypt)
- Automatic database backups to S3-compatible storage
- Team support with roles and permissions

---

## Requirements

| Item | Minimum |
|---|---|
| CPU | 2 cores |
| RAM | 2 GB |
| Disk | 10 GB |
| OS | Ubuntu LTS (22.04 or 24.04 recommended) or Debian |
| Access | Root (or sudo) SSH access |

Source: [Coolify, Start with Self-hosted](https://coolify.io/docs/installation)

---

## Before you start

- Use a **fresh server**. Don't install Coolify on a server that already runs another control panel (CloudPanel, cPanel, etc.) or a web server on ports 80/443.
- If you previously installed another panel, **rebuild or reinstall the OS** from your VPS provider's dashboard first.
- Use **Ubuntu 24.04 LTS**. Non-LTS Ubuntu releases can behave differently, according to the official docs.
- Know your server's public IP address.

---

## Step 1: Connect to your server

```bash
ssh root@YOUR_SERVER_IP
```

With a private key:

```bash
ssh -i path/to/your_private_key root@YOUR_SERVER_IP
```

If you log in as a sudo user instead of root, switch to a root shell:

```bash
sudo -i
```

---

## Step 2: Update the system

```bash
apt update && apt -y upgrade && apt -y install curl
```

---

## Step 3: Install Coolify

Run the official installer:

```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```

The script installs the required packages (including Docker if it is missing) and starts Coolify. When it finishes, it prints a "Congratulations!" message with your dashboard link.

### Option: pre-create the admin account (recommended)

This stops anyone else from claiming the admin account before you do. Replace the email and password with your own:

```bash
env ROOT_USERNAME=admin \
ROOT_USER_EMAIL=you@example.com \
ROOT_USER_PASSWORD='ChangeThisStrongPassword!' \
bash -c 'curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash'
```

While these variables are set, browser registration stays closed and the root account is created from these values.

> [!WARNING]
> Never commit real passwords or emails to a public repo. Use your own values only on your server.

---

## Step 4: Create your admin account

Open the dashboard in your browser:

```
http://YOUR_SERVER_IP:8000
```

If you did not pre-create the admin, **register immediately**. Whoever reaches the registration page first becomes the instance admin and gains root-level control of the server.

If the page shows **"Setup window closed"**, run this on the server and reload the page:

```bash
docker restart coolify
```

---

## Step 5: Back up your secrets

Coolify generates installation secrets, including `APP_KEY`, which encrypts values in its database. You need this file to restore Coolify from a backup.

```bash
cat /data/coolify/source/.env
```

Copy the contents somewhere safe, such as a password manager. **Do not publish this file.**

---

## Step 6: Open the firewall ports

Open these in your VPS provider's firewall (and `ufw` if you use it):

| Port | Purpose |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 8000 | Coolify dashboard |

Some guides also list ports 6001-6002 for Coolify's realtime features. Check the official docs for the current full list.

If you use `ufw`:

```bash
apt -y install ufw
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 8000/tcp
ufw enable
```

> [!IMPORTANT]
> Allow port 22 **before** running `ufw enable`, or you will lock yourself out of SSH.

---

## Next steps

Once Coolify is running:

1. Add or confirm your server under **Servers**.
2. Create a **Project** and an **Environment**.
3. Add a resource: an application from Git, a Docker image, a one-click service, or a **database** such as PostgreSQL.
4. Point a domain at your server and enable HTTPS.
5. Set up automatic database backups to S3-compatible storage.

---

## Teams and users

Coolify supports multiple users through teams. Each person gets a role per team:

| Role | Access |
|---|---|
| **Owner** | Operates resources, manages team settings, and controls who can be an Owner |
| **Admin** | Operates resources, manages servers, credentials and members |
| **Member** | Read-only by default; access can be limited to specific projects or resources |

Invite people from **Teams, then Members**, and give each person the lowest role they need.

> [!CAUTION]
> Write access on resources that run on the Coolify server itself can allow root-level access to that server. Only grant it to people you fully trust, and keep Coolify updated.

See the [official roles and permissions docs](https://coolify.io/docs/core/team/roles-and-permissions).

---

## Troubleshooting

**Dashboard won't load**

```bash
docker ps                          # coolify containers should show "Up"
docker logs coolify --tail 50      # check recent errors
docker restart coolify             # restart Coolify
ss -tlnp | grep -E ':8000|:80|:443'   # check ports are listening
curl -I http://localhost:8000      # 200 or 302 means it's up locally
```

If it works locally but not from your browser, check your firewall and your provider's security group for port 8000.

**"Setup window closed"**

```bash
docker restart coolify
```

**Port 80/443 already in use**

Another web server or panel is installed. Use a clean server or reinstall the OS.

**`ufw: command not found`**

```bash
apt -y install ufw
```

---

## Credits

- **[Coolify](https://coolify.io)** by [coolLabs Solutions Kft.](https://coollabs.io) and its [contributors](https://coolify.io/contributors). Source code: [github.com/coollabsio/coolify](https://github.com/coollabsio/coolify)
- Installation steps are based on the [official Coolify documentation](https://coolify.io/docs/installation).
- Banner image: source and author to be confirmed (originally found at `calisia-code.pl`). Replace this line with the real author, link and license, or remove the banner if it can't be credited.
- Badges by [Shields.io](https://shields.io).

*"Coolify" and the Coolify logo are trademarks of coolLabs Solutions Kft.*

---

## Licenses

| Component | License |
|---|---|
| This guide (text and code snippets) | [MIT](LICENSE) |
| Coolify (software) | [Apache License 2.0](https://github.com/coollabsio/coolify/blob/v4.x/LICENSE) |
| Coolify name and logo | Trademarks of coolLabs Solutions Kft. See the [trademark policy](https://coolify.io/trademark) and [branding guidelines](https://coolify.io/branding) |
| Geist font (used by Coolify's branding) | [SIL Open Font License 1.1](https://coolify.io/branding) |

### Logo usage

The Coolify name and logo appear here only to identify the software this guide is about. Coolify's branding guidelines ask that the logo is not altered, is not made more prominent than the author's own brand, and is not used as part of anyone else's logo. The banner at the top is not an official Coolify asset unless stated in the Credits. For commercial use of the name or logo, get written permission from coolLabs.

---

## Author

<div align="center">

**mkdevzz**

[![GitHub](https://img.shields.io/badge/GitHub-mkdevzz-181717?style=for-the-badge&logo=github)](https://github.com/mkdevzz)

If this guide helped you, consider giving the repo a star.

Found a mistake? Open an [issue](../../issues) or submit a pull request.

</div>
