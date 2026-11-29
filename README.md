<p align="center">
  <img src="assets/playstore-listing/logo.png" alt="Stacks logo" width="128" height="128" />
</p>

<h1 align="center">Stacks</h1>

<p align="center">Manage your Docker stacks from an Android phone.</p>

<p align="center">
  <a href="#screenshots">Screenshots</a> ·
  <a href="#supported-services">Supported services</a> ·
  <a href="#service-setup-guides">Setup</a> ·
  <a href="#troubleshooting--raising-issues">Troubleshooting</a> ·
  <a href="#privacy--terms">Privacy &amp; Terms</a>
</p>

## Overview

Open Stacks to see which services are online, check why a container stopped, or pull up a shell. You can keep your Komodo, Portainer, Docker API, SSH, NPMplus, and AdGuard Home connections on one dashboard.

You’ll need **Android 12 or later**. Your phone connects straight to the addresses you enter, over your local network, a VPN, or a reverse proxy. There’s no Stacks account to set up.

## Screenshots

<p align="center">
  <img src="assets/playstore-listing/screenshot_dashboard.png" alt="Connected services dashboard" width="220" />
  <img src="assets/playstore-listing/screenshot_service.png" alt="Service workspace and servers" width="220" />
  <img src="assets/playstore-listing/screenshot_stacks.png" alt="Stacks list with lifecycle controls" width="220" />
</p>
<p align="center">
  <img src="assets/playstore-listing/screenshot_add_service.png" alt="Add Service provider selection" width="220" />
  <img src="assets/playstore-listing/screenshot_updates.png" alt="Updates tab" width="220" />
  <img src="assets/playstore-listing/screenshot_manage.png" alt="Manage tab" width="220" />
</p>

## Supported Services

| Service | What you can connect |
| --- | --- |
| **Komodo** | One connection covers the servers managed by that Komodo instance. |
| **Portainer** | One connection covers the environments managed by that Portainer instance. |
| **Docker API** | Add each Docker engine separately. You can pair each engine with one SSH connection for host files and a host shell. |
| **SSH Connection** | Add each host separately to use its shell and manage Docker and Compose. |
| **NPMplus** | Connect to each NPMplus admin endpoint to manage proxy hosts, certificates, and the default unknown host. |
| **AdGuard Home** | Connect to each admin endpoint to see DNS activity and manage protection, filters, rewrites, and clients. |

What you can do on a particular server depends on your account permissions and the files it can access.

## Features by Service

### Komodo

Pick a server to see its CPU, memory, storage, tags, and stacks. You can create a stack from a template, write Compose in the app, use a Git repository, or point to files already on the host.

- Open a stack’s **Compose** or **Environment** tab to edit it. Compose has Table and Raw modes and a YAML formatter. Environment values are hidden by default.
- For a Git-backed stack, tap refresh in **Compose** to compare the upstream files with the last deployed copies. You can check for changes while the stack keeps running.
- Start, restart, or stop a stack, check for image updates, or deploy it. Choose **Destroy** to take a stack down and keep its Komodo record, or **Delete Stack** to remove the record.
- Start, stop, or restart a container, read its logs, or open `sh`, `bash`, or an attach session.
- Review operation history, run configured procedures and actions, manage Git provider and registry accounts, and browse or prune host images.
- Use **Search stacks**, **Server**, and **Tag** on the Stacks tab to narrow the list.

### Portainer

Pick an environment to see its stacks and available CPU, memory, and container information. Create a stack from Compose you write in the app or from a Git repository.

- Use **Details**, **Compose**, and **Environment** to inspect a stack and edit the fields Portainer supports.
- On a Git-backed stack, tap refresh in **Compose** to compare the main file with the deployed copy. The read-only preview lets you see what’s upstream without redeploying. Older private repositories may ask for Git credentials for that check.
- Use **Pull Image & Redeploy** to pull images and recreate services, or **Delete Stack** to remove a stack.
- Start, stop, or restart containers, open their logs or terminals, view Docker events, manage registries and Git credentials, and browse or prune images.
- Search stacks and environments on their tabs. Environment cards show the snapshot time when Portainer provides it. In the Git redeploy confirmation, clear **Pull latest images** to redeploy without requesting an image pull.

### NPMplus

- **Hosts** lets you add, edit, and delete proxy hosts and select a TLS certificate for each host.
- **Certificates** lets you issue or renew a Let's Encrypt certificate, add or replace a custom PEM certificate, and delete certificates. Let's Encrypt issuance uses HTTP validation. For a custom TLS certificate, enter the full chain and matching PEM private key.
- **Settings** shows the signed-in profile and resource counts. Under **Default Unknown Host**, tap **Edit** to choose what NPMplus serves for unmatched domains.

Pull down in any NPMplus tab to refresh.

- Use **Enable Host** or **Disable Host** on a proxy card. The Certificates tab puts the soonest expiry first. If a new PEM upload fails after creating the certificate, Stacks opens that entry for replacement when NPMplus returns it.

### AdGuard Home

- **Statistics** shows DNS totals and average processing time. **Top Clients** and **Top Blocked Domains** show up to five entries each. Tap a ranking header's arrow to collapse or expand it.
- **Settings > General** shows DNS protection and lets you toggle it or clear the DNS cache. **DNS Settings** lists the full upstream addresses. Tap **Edit** to add, edit, or remove individual upstream servers and change DNSSEC.
- **Settings > Filter Settings** lets you enable filtering, choose the update interval, manage blocklists and allowlists, and edit custom rules one per line. The editor scrolls within the dialog and flags large drafts. Scroll down to add, edit, or delete DNS rewrites and persistent clients.
- Open **Query Log** to see recent DNS requests. Enter a domain or client IP and tap **Search**. Use **Newer** or **Older** to move between pages, or pull down to return to the latest results for your search. Query cards show the filtering outcome, response status, upstream, and latency when available.

### Docker API

Open an engine to see its capacity, recent events, Compose projects, standalone containers, and images. You can start, stop, and restart containers, read their logs, open `sh` or `bash` in running containers, and prune unused images after confirming.

If you want to edit a project’s Compose or environment files, use **Add Host Access** to connect over SSH. Once it’s set up, open the project’s **Compose** or **Environment** tab to edit existing files. Save your changes, then use **Redeploy** or **Pull Image & Redeploy** when you’re ready. The terminal icon in the Docker service’s title bar opens a shell on the host.

**Pull Images & Restart** downloads images and restarts the running containers with their existing configuration and images. Use a Compose redeploy to apply a new image or a saved Compose change.

- Open **Images > Pull Image** to download an image by registry reference. Container cards show published ports and health when the engine reports them.

### SSH Connection

Use your SSH account to manage Docker on a host. You can see recent events and images, and start, stop, restart, or read logs for containers. The terminal icon in the service’s title bar opens a host shell. A container’s terminal icon opens a shell inside that container.

Use **Add Stack** to deploy an existing Compose file. To change a stack, open its **Compose** or **Environment** tab, edit the files, and redeploy when ready. Stacks looks for projects under the **Root Directory**, which defaults to `/srv/stacks`. You can change it in the service’s three-dot menu or under **Stack Details**.

Your SSH account needs permission to run Docker and Docker Compose v2. File editing also needs SFTP access and permission to read and write the project files.

For both Docker API and SSH, **Delete Stack** removes the project’s containers and networks, even if its Compose file is missing. Stacks keeps volumes and images. If the files are accessible over SSH, you can also choose to delete the Compose and environment files listed in the confirmation. The files are kept by default.

- Container cards show published ports and health when available. When changing the project root, **Verify and save** checks the directory on the SSH host.

### Across the App

- Hold and drag a service card to move it. Stacks remembers the order and keeps your place in service lists as you browse.
- Tap or swipe between service tabs. Pull down to refresh while the last known status stays visible. If Stacks is still waiting for the first status result, the card shows **Checking**. An amber **Offline** badge identifies unavailable connections.
- Container logs refresh every five seconds. You can also refresh them yourself and choose to see the last 100, 500, or 1,000 lines.
- To change your terminal shortcuts, open **Settings > Quick Commands** or scroll to the end of the terminal shortcuts and tap the pencil. Put one command on each line and tap **Save**. Tap a shortcut in the terminal to run it.
- In **Settings**, pick Light or Dark mode. Under **Settings Backup**, tap **Export** and choose **Plain JSON** or **Password-protected**. **Import** opens either format and asks for the password when needed. Check **About** for your app version, **Credits** for project links, and **Feedback & Support** to report a problem or suggest a feature.
- In **Logs**, use **Find in logs** below the output and **Previous** or **Next** to jump between text matches. Use the controls above the output to toggle **Timestamps** or choose 100, 500, or 1000 lines. Logs refresh while the screen is active and stay in place when you scroll back to read older output.
- Logs and Terminal show ANSI colors and text styles when the server sends them. In a shell session, use the arrow icons at the start of the quick-command row or the keyboard arrow keys to recall commands. The title bar has **Text size** and **Clear output** actions. Stacks reports the visible rows and columns to the session when the terminal area or text size changes.

### SSH host access for Komodo and Portainer

Open your service, select the **Servers** tab, and choose **Add SSH Host** on the server or environment card. Enter that host’s SSH endpoint and credentials, then verify its host key fingerprint before saving. Use **Host Terminal** on the same card to run host commands, including Docker commands if your SSH account has permission. Use **Edit SSH Host** to change the connection.

### Premium Access

Premium is currently active for everyone.

Premium unlocks custom terminal shortcuts, Compose and environment editing in Table mode, YAML formatting in Raw mode, adding registries and Git providers in Komodo and Portainer, and SSH host access for Docker API connections, Komodo servers, and Portainer environments. You can still edit Compose and environment files in Raw mode wherever your connection supports it. Built-in terminal shortcuts and standalone SSH connections are available without Premium.

With Premium, **Settings > Credentials** lists credentials for services and SSH hosts alongside entries you add yourself. Use **Add Credentials** to save a **Username & Password**, **Key & Secret**, or **Username & Private Key**. Paste the private key or tap the **Choose Key File** upload icon next to the eye to import it. Enter a passphrase if the key requires one.

Tap the service or host count on a credential to see which connections use it. Use **Edit** to change its name. **Delete** is available when the count is zero.

Tap **Select Credentials** below the authentication fields to use an existing entry. The button appears when a credential matches the selected authentication type. **Save Credentials** appears for credential values that are new to Stacks. Stacks verifies the connection when you tap **Connect**. Saved credentials stay on the device and are excluded from settings backups. To replace the credentials for a service, open its three-dot menu and choose **Edit Credentials**.

With Premium, use **Settings > Show Service Logos** to display provider logos. Free accounts use generic service icons.

In the Compose table, tap **+** beside a collection to add an entry. Tap the value pencil and choose **Delete** to remove an eligible entry. To expose a port, tap **+** on the `expose` row to create the list, then tap **+** on the section header to add a port. Optional **restart** and **healthcheck** settings have their own add shortcuts. Changes remain in the draft until you save. Tap the pencil beside a key to rename it. For service, network, and named volume names, Stacks previews the references it can update in the current file before you apply the change.

## Service Setup Guides

### Connecting Komodo

1. Tap **+** on the dashboard and choose **Komodo**.
2. Give the connection a **Server Alias** and enter the **Komodo Endpoint**, for example `http://192.168.1.100:9120` or `https://komodo.example.com`.
3. Choose how to sign in.
   - **Username & Password** uses your Komodo account. Enter the six-digit code if two-factor authentication is enabled. After you sign in, Stacks tries to create a dedicated key for future connections.
   - **API Key & Secret** uses credentials you create in your Komodo profile’s API key settings. Paste both into Stacks.
4. Tap **Connect**. If Android asks for local network access, allow it so Stacks can reach a server on your LAN.

### Connecting Portainer

1. In Portainer, go to **My account > Access tokens**. Create a token for Stacks and copy it when it’s shown.
2. In Stacks, tap **+** and choose **Portainer**.
3. Enter a **Server Alias**, the **Portainer Endpoint** (for example, `https://192.168.1.100:9443`), and your **Access token**.
4. If your HTTPS endpoint uses a self-signed or private-CA certificate, enter its verified **Certificate SHA-256 fingerprint** if Android doesn’t already trust it.
5. Tap **Connect** and allow local network access if prompted.

### Connecting NPMplus

1. Tap **+** and choose **NPMplus**.
2. Enter a **Server Alias** and the HTTPS URL of your NPMplus admin interface, for example `https://192.168.1.100:81`.
3. For a self-signed certificate, enter its SHA-256 fingerprint after verifying it against your server.
4. Enter the email and password for your NPMplus local account. Tap **Connect**, then enter your two-factor code if prompted.
5. To reconnect after the session expires, tap **Sign in** in the workspace or use the pencil on the service card.

### Connecting AdGuard Home

1. Tap **+** and choose **AdGuard Home**.
2. Enter a **Server Alias** and the URL of your AdGuard Home admin interface, such as `https://adguard.example.com`. For a self-signed HTTPS certificate, enter its verified SHA-256 fingerprint.
3. Enter your AdGuard Home username and password or select a saved username and password. Tap **Connect**.
4. Open **Statistics** to view DNS activity or **Settings** to manage the server. Pull down in either tab to refresh.

### Connecting Docker API

1. Make sure your phone can reach the Docker API over a trusted network, VPN, or secured reverse proxy. Use TLS and authentication over untrusted networks.
2. In Stacks, tap **+** and choose **Docker API**.
3. Enter a **Server Alias** and a **Docker Endpoint**, for example `https://docker.example.com:2376`.
4. Choose the authentication your endpoint expects.
   - **Client certificate** uses a certificate and private key installed in Android’s credential settings. Tap **Choose certificate** to select it.
   - **Proxy bearer token** uses the token required by your HTTPS reverse proxy.
   - **None** is for endpoints already protected by a trusted private network or another access control.
5. If needed, enter the verified **Certificate SHA-256 fingerprint** for the HTTPS endpoint.
6. Tap **Connect**. Repeat for each engine you want to add.

#### Adding SSH Host Access to a Docker Engine

1. On the Docker service’s **Servers** tab, tap **Add SSH Host** on the server card. You can also use **Add Host Access** in the three-dot menu or from **Compose** or **Environment**.
2. Enter the **SSH Endpoint**, **Username**, and **Root Directory**. Leave `/srv/stacks` as the root if that’s where you keep your projects.
3. Choose **Password**, **Private key**, or **No authentication**. Paste a private key or pick a key file, and enter its passphrase if it has one. **No authentication** requires a server that accepts an unauthenticated session or an empty password.
4. Enter the verified **Host key SHA-256 fingerprint** or compare the fingerprint shown on first connection with your server’s known host key before trusting it.
5. Tap **Save Host Access**. The SSH account needs to reach the same Docker engine as your API connection and have access to the project files.

Host access is part of that Docker service on the dashboard. To change it, choose **Edit SSH Host** on the server card or **Edit Host Access** in the three-dot menu. The server card also offers **Host Terminal** after setup. If you change the Docker API endpoint, set up host access again for the new engine.

#### Adding SSH Host Access to a Komodo Server or Portainer Environment

On the **Servers** tab, tap **Add SSH Host** and enter the SSH endpoint and authentication details. **Root Directory** is optional. Verify the host key and tap **Save Host Access**.

### Connecting SSH

1. Tap **+** and choose **SSH Connection**.
2. Enter a **Server Alias**, **SSH Endpoint** (for example, `ssh://192.168.1.100:22`), **Username**, and **Root Directory**.
3. Choose **Password**, **Private key**, or **No authentication**. Use **No authentication** only with a server that accepts an unauthenticated session or an empty password.
4. Enter a verified **Host key SHA-256 fingerprint**, or verify the fingerprint shown on first connection against your server’s known host key.
5. Tap **Connect**. Open the service to manage its stacks and containers, or tap the terminal icon for a host shell.

## Troubleshooting & Raising Issues

- **Stacks can’t reach the server.** Check your Wi-Fi or VPN, the endpoint address and port, and the server firewall. If you previously denied local network access, you can enable it in Android’s app settings.
- **Sign-in failed.** Tap the pencil on the service card to check the connection details. Make sure your token is still valid or your SSH username, key, or password is correct. For Docker host access, use **Edit Host Access** instead.
- **The certificate or SSH host key changed.** Verify the new fingerprint against your server before updating the connection.
- **The Compose or Environment tab asks for host access.** Open the Docker service menu and tap **Add Host Access** to give Stacks an SSH connection for the project files.
- **A Compose or environment file is missing.** Check the **Root Directory**, file location, and SSH permissions. If Komodo or Portainer keeps the file in its own data volume, use that service’s editor or make the file accessible to the SSH account, then tap **Reload**.
- **Host access points to a different engine.** Check which Docker engine the SSH account is using. It must be the one you added through the Docker API.
- **The host terminal button is unavailable.** Finish setting up SSH authentication and verify the host key.
- **A Docker container terminal fails through a reverse proxy.** Check that the proxy forwards the connection upgrade.
- **The Compose editor flags a YAML error.** Switch to **Raw** and tap **Format** to use two-space indentation while keeping your blank lines. If it points to a line and column, fix the syntax there and try again. Tap **Save** when you’re done.
- **The file changed while you were editing.** Reload it and review your edits against the latest copy before saving again.
- **You pulled an image but the container is still on the old version.** Redeploy to recreate the container with the new image. Use **Pull Image & Redeploy** with SSH host access, or redeploy through Komodo or Portainer.

### Reporting an Issue

Found a bug or missing a feature? Open an issue and include your Android version and device model, which service you’re using and its version, and whether you connect over local Wi-Fi, a VPN, or a reverse proxy. For bugs, tell us what you expected, what happened, and how to reproduce it. An on-screen error or screenshot can help once you’ve removed passwords, tokens, keys, and other private details. [GitHub issue tracker](https://github.com/pradumnk-mahanta/stacks-docs/issues)

## Privacy & Terms

Stacks has no ads or analytics. Settings, credentials, and cached service information stay on your device. Android Keystore protects your saved credentials, and Stacks sends authentication details only when needed to connect to the services you configure. Connections go directly to your servers. Google Play handles Premium purchases and reports purchase status to the app.

Settings backups leave out credentials, private keys, saved certificate and SSH host trust, and terminal quick commands. On a new device, sign in again and verify your certificates or host keys. [Privacy Policy](PRIVACY_POLICY.md)

Use Stacks with infrastructure you’re authorized to access. You’re responsible for securing your endpoints, keeping backups, and reviewing actions like redeploying stacks, deleting resources, and pruning images. Stacks is provided as is, without warranties. [Terms and Conditions](TERMS_AND_CONDITION.md)
