<p align="center">
  <img src="assets/playstore-listing/logo.png" alt="Stacks logo" width="128" height="128" />
</p>

<h1 align="center">Stacks</h1>

Stacks brings your self-hosted services together on your Android phone. Open the dashboard to see which servers are online, read the logs from a stopped container, renew a proxy certificate, or find out why a DNS request was blocked.

You’ll need **Android 12 or later** and a way to reach your server, such as home Wi-Fi or a VPN. Stacks connects directly to the addresses you give it. You can get started with the account you already use for your service.

[Connect a service](#connect-your-first-service) · [Screenshots](#screenshots) · [Everyday tasks](#everyday-tasks) · [Troubleshooting](#troubleshooting) · [Privacy & terms](#privacy--terms)

## Connect your first service

Tap **+** on the dashboard and choose the service you use. The **Server Alias** is the name you’ll see on your phone, so choose something you’ll recognize, like *Home NAS*. If Android asks for local network access, allow it to reach a server on your LAN.

| Choose | What one connection gives you |
| --- | --- |
| [Komodo](#connecting-komodo) | All the servers and stacks your Komodo account can manage. |
| [Portainer](#connecting-portainer) | The environments and stacks available to your Portainer account. |
| [Docker API](#connecting-docker-api) | One Docker engine. Pair it with SSH if you also want a host shell or access to Compose files. |
| [SSH Connection](#connecting-ssh) | One host. Open a shell and work with its Docker containers and Compose projects. |
| [NPMplus](#connecting-npmplus) | One HTTPS admin interface for proxy hosts and TLS certificates. |
| [AdGuard Home](#connecting-adguard-home) | One DNS server’s statistics, query log and filtering settings. |

### Connecting Komodo

1. Enter the alias and your **Komodo Endpoint**, such as `https://komodo.example.com`.
2. Choose **Username & Password** to use your Komodo account, or **API Key & Secret** to use a key from your Komodo profile. For account sign-in, enter the six-digit code if prompted.
3. Tap **Connect**, then open the service and pick a server.

Use **Stacks** to filter by server, tag or stack name. You can create a stack from a template, inline Compose, Git or files on the host. Open a stack to edit its Compose or environment, deploy it, or check Git for changes before redeploying. **Destroy** takes a stack down and keeps its Komodo record. **Delete Stack** removes the record. You can also review updates, run configured procedures and actions, manage Git and registry accounts, and browse or prune images.

When you sign in with a password, Stacks tries to create a dedicated API key. If you later remove that connection, the confirmation identifies the generated key when its name is available. Remove the connection on your phone and revoke the key in your Komodo account when you’re finished with it.

### Connecting Portainer

1. In Portainer, open **My account → Access tokens**. Create a token for Stacks and copy it.
2. In Stacks, enter the alias, your **Portainer Endpoint** (for example, `https://192.168.1.100:9443`) and the access token. If Android doesn’t trust your server’s certificate, enter the SHA-256 fingerprint after checking it against the server.
3. Tap **Connect**, then choose an environment.

Open **Stacks** to create a stack from Compose or Git. A stack’s **Details**, **Compose** and **Environment** tabs show what you can inspect or edit. For Git stacks, refresh **Compose** to preview upstream changes, then choose **Redeploy from Git** when you’re ready. Older private repositories may ask for Git credentials. Clearing **Pull latest images** skips a forced pull. Missing images and Compose pull policies still apply. You can also inspect containers, open logs or a terminal, review Docker events, manage registries and Git credentials, and browse or prune images.

### Connecting Docker API

1. Enter an alias and the address of one engine, such as `https://docker.example.com:2376`.
2. Choose the authentication your endpoint expects. For a client certificate, pick the certificate and private key installed in Android. For a proxy bearer token, enter the token from your HTTPS proxy. Choose **None** only if the endpoint is already protected by a trusted private network or other access control. Use TLS and authentication over untrusted networks.
3. If the server uses a private certificate, verify its SHA-256 fingerprint before trusting it. Tap **Connect**. Repeat for any other engines.

Open the engine to see capacity, events, Compose projects, containers and images. Container cards show published ports and health when available. You can start, stop or restart a container, read its logs, or open a shell in a running container. Under **Images**, you can pull an image by name or prune unused images. Add SSH host access below if you want to edit project files.

### Connecting SSH

1. Enter an alias, the **SSH Endpoint** (for example, `ssh://192.168.1.100:22`), your username and the **Root Directory** where you keep projects. The default is `/srv/stacks`.
2. Choose password or private-key authentication. Paste the key or choose a key file, and enter its passphrase if needed. **No authentication** works only if the server accepts an unauthenticated session or an empty password.
3. Enter the host’s verified SHA-256 fingerprint, or compare the fingerprint shown on first connection with the server’s known host key. Tap **Connect**.

The terminal in the service title bar opens a shell on the host. A terminal on a container card opens inside that container. To manage projects, the SSH user needs access to Docker and Compose v2. To edit files, it also needs SFTP and read/write access to the project directory. Use **Add Stack** to deploy an existing Compose file. You can change the root directory later from the service menu or stack details.

### Connecting NPMplus

1. Enter an alias and the **HTTPS URL of the admin interface**, such as `https://192.168.1.100:81`. Verify the fingerprint if it uses a self-signed certificate.
2. Enter your NPMplus email and password. To let Stacks reconnect when the session expires, tap **Save Credentials** before connecting, or use **Select Credentials** to choose an existing password. Tap **Connect** and enter your two-factor code if prompted.

When the session expires, Stacks uses the password linked to this connection to sign in again. If the password is unavailable, is rejected, or the server asks for a new two-factor code, tap **Sign In** in the service to reconnect.

Open **Hosts** to add a proxy host, set its destination and certificate, or switch it on or off. **Certificates** lists the soonest expiry first. You can issue or renew a Let’s Encrypt certificate with HTTP validation, or upload a custom certificate’s full PEM chain and matching private key. If an upload is interrupted after the entry is created, choose **Replace** on its recovery card. Under **Settings → Default Unknown Host**, choose what visitors see for an unmatched domain.

### Connecting AdGuard Home

1. Enter an alias and the HTTP or HTTPS address of your AdGuard Home admin interface. For a self-signed HTTPS certificate, verify the fingerprint against your server.
2. Enter your AdGuard Home username and password, or select saved credentials. Tap **Connect**.

Open **Statistics** to see DNS activity, top clients and blocked domains. To investigate a request, open **Query Log**, search for a domain or client IP, and use **Newer** or **Older** to page through results. **Settings** is where you can toggle protection, clear the DNS cache, edit upstream servers and DNSSEC, manage blocklists and allowlists, and edit custom rules, rewrites and persistent clients.

### Adding SSH host access to an existing service

1. Open **Servers** in Docker API, Komodo or Portainer. On the engine, server or environment you want, tap **Add SSH Host**.
2. Enter that host’s SSH address and credentials. For Docker, enter the directory containing the projects and make sure the SSH account reaches the same engine as the API. The root directory is optional for Komodo and Portainer.
3. Verify the SSH host key and tap **Save Host Access**. Use **Host Terminal** on that card to open a shell or **Edit SSH Host** to change the connection.

Each Docker API connection can have one paired SSH host. If you change the engine endpoint, set up host access again. Komodo and Portainer keep host access separately for each managed server or environment.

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

## Everyday tasks

**Find a service.** Hold and drag dashboard cards to arrange them. Tap a card to open it, swipe between its tabs and pull down to refresh. **Checking** means Stacks is waiting for the first result. **Offline** means it couldn’t reach that connection.

**Read logs or use a terminal.** Logs refresh every five seconds while the viewer is active. Choose 100, 500 or 1,000 lines, toggle timestamps, or use **Find in logs** and step through matches. If a refresh fails, you can still read the last output. In Terminal, scroll back to read earlier output and tap **Jump to prompt** when you want to follow along again. The arrow buttons recall previous commands. Customize the shortcut row in **Settings → Quick Commands**, one command per line.

**Edit and deploy a stack.** Open **Compose** or **Environment** to make a change. Raw mode lets you edit the file directly. In Table mode, use **+** to add an entry and the pencil to edit it. For example, to add an exposed port, create the `expose` list and then add the port to it. Save the draft, then redeploy when you want the change to take effect. On Docker API, **Pull Images & Restart** downloads images and restarts the existing containers. Use a Compose redeploy to recreate them with the new image. On Docker API and SSH, **Delete Stack** removes the project containers and networks. Volumes and images stay in place. Removing accessible Compose and environment files is a separate choice in the confirmation.

**Reuse a sign-in.** Open **Settings → Credentials → Add Credentials** to save a password, key and secret, or SSH private key. In a compatible setup form, **Select Credentials** fills in a saved entry and **Save Credentials** stores a new one. Tap an entry’s usage count to see which services or hosts use it. You can rename an entry or delete an unused one. To change a service’s sign-in, choose **Edit Credentials** from its three-dot menu.

**Move your settings to another phone.** Open **Settings → Settings Backup → Export** and choose plain JSON or a password-protected file. On the other phone, tap **Import** and review the preview before replacing the service list and appearance settings. If saving fails, the preview stays open for another try. Backups leave out credentials, private keys, trusted fingerprints and terminal shortcuts. On a new phone, sign in and verify trust again.

**Personalize the app.** Settings includes light and dark themes and a switch for service logos. Premium is currently enabled for everyone. Its features include service logos, saved credentials, custom terminal shortcuts, Table editing, YAML formatting, adding registry and Git accounts, and pairing SSH hosts with Docker API, Komodo or Portainer.

## Troubleshooting

| What you see | What to try |
| --- | --- |
| A service is offline | Check Wi-Fi or VPN, address, port and firewall. If you denied local network access, enable it in Android’s app settings. |
| Sign-in fails or the certificate or SSH key has changed | Check the credentials from the service card’s pencil. Verify a changed fingerprint on the server before updating the connection. For paired Docker SSH credentials, use **Edit Host Access**. |
| Compose or Environment can’t open a file | For Docker API, add SSH host access. Check the project root, file location, permissions and that SSH reaches the same engine. If the file lives inside a Komodo or Portainer data volume, use that service’s editor or make the file accessible, then reload. |
| A terminal won’t open | For a host shell, check SSH authentication and the host key. For a Docker API container behind a reverse proxy, check that the proxy forwards the connection upgrade. |
| A Compose edit won’t save | In Raw mode, use **Format** and check the reported line and column for YAML errors. If the source changed since you opened it, reload and compare your edits before saving. |

To report a bug or request a feature, open **Settings → Feedback & Support**. For bugs, include your Android and service versions, how your phone reaches the server, what you tried and what happened. Remove passwords, tokens and private details from screenshots or error messages. [GitHub issue tracker](https://github.com/pradumnk-mahanta/stacks-docs/issues)

## Privacy & terms

Stacks has no ads or analytics. Your settings, credentials and cached service information stay on your phone. Android Keystore protects saved credentials, and the app connects directly to the servers you configure. Google Play handles Premium purchases when billing is active. [Privacy policy](PRIVACY_POLICY.md)

Use Stacks with infrastructure you’re authorized to manage. Keep backups and review confirmations before deleting a stack, pruning images or redeploying services. Stacks is provided as is, without warranties. [Terms and conditions](TERMS_AND_CONDITION.md)
