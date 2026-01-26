# Service Configuration

This guide explains how to configure PrivUtil to run as a background service on various platforms.

## 🐧 Linux (systemd)

Most modern Linux distributions use `systemd`.

1. Create a service file:

   ```bash
   sudo nano /etc/systemd/system/privutil.service
   ```

2. Paste the following configuration (adjust paths as needed):

   ```ini
   [Unit]
   Description=PrivUtil Developer Utility Suite
   After=network.target

   [Service]
   Type=simple
   User={USER}
   WorkingDirectory={PATH_TO_PRIVUTIL}
   ExecStart={PATH_TO_PRIVUTIL}/privutil --port 8090
   Restart=on-failure

   [Install]
   WantedBy=multi-user.target
   ```

3. Enable and start the service:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable privutil
   sudo systemctl start privutil
   ```

---

## 🍎 macOS (launchd)

macOS uses `launchd` for managing services.

1. Create a `.plist` file in `~/Library/LaunchAgents/`:

   ```bash
   nano ~/Library/LaunchAgents/com.privutil.app.plist
   ```

2. Add the following content:

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
   <plist version="1.0">
   <dict>
       <key>Label</key>
       <string>com.privutil.app</string>
       <key>ProgramArguments</key>
       <array>
           <string>{PATH_TO_PRIVUTIL}/privutil</string>
           <string>--port</string>
           <string>8090</string>
       </array>
       <key>RunAtLoad</key>
       <true/>
       <key>KeepAlive</key>
       <true/>
       <key>StandardOutPath</key>
       <string>/tmp/privutil.stdout.log</string>
       <key>StandardErrorPath</key>
       <string>/tmp/privutil.stderr.log</string>
   </dict>
   </plist>
   ```

3. Load the service:
   ```bash
   launchctl load ~/Library/LaunchAgents/com.privutil.app.plist
   ```

---

## 🪟 Windows (NSSM)

Windows doesn't have a built-in "simple" flag-based service manager like systemd, so we recommend using [NSSM (Non-Sucking Service Manager)](https://nssm.cc/).

1. Download and extract **NSSM**.
2. Open an Administrative Command Prompt and run:
   ```cmd
   nssm install PrivUtil
   ```
3. In the GUI that appears:
   - **Path**: Path to `privutil.exe`
   - **Startup directory**: Directory containing the executable
   - **Arguments**: `--port 8090`
4. Click **Install service**.
5. Start the service via `Services.msc` or `nssm start PrivUtil`.

---

## 🧪 Verification

Once configured, verify that the service is running:

1. Open your browser and navigate to `http://localhost:8090`.
2. Check the logs if something goes wrong (e.g., `journalctl -u privutil` on Linux).
