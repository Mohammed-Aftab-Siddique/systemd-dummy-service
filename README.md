# Creating a Systemd Service on Linux

This guide explains how to create a `systemd` service that:

- ✅ Starts automatically on system boot
- ✅ Runs in the background
- ✅ Automatically restarts if it crashes or exits
- ✅ Can be managed using `systemctl`

---

## Prerequisites

- Linux distribution using **systemd** (Ubuntu, Debian, Linux Mint, Fedora, etc.)
- A shell script or executable that you want to run as a service

Example script:

```bash
#!/bin/bash

while true; do
  echo "Dummy service is running..." >> /var/log/dummy-service.log
  sleep 10
done
```

Save it as:

```text
/usr/local/bin/my-script.sh
```

Make it executable:

```bash
sudo chmod +x /usr/local/bin/my-script.sh
```

---

# Step 1: Create the Service File

Create a new service file.

```bash
sudo nano /etc/systemd/system/my-service.service
```

Add the following contents:

```ini
[Unit]
Description=My Background Service

[Service]
Type=simple
ExecStart=/usr/local/bin/my-script.sh
WorkingDirectory=/home/user
User=sam

Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

> Replace `user` with your Linux username.

---

# Step 2: Reload Systemd

Whenever a new service is created or modified, reload the systemd daemon.

```bash
sudo systemctl daemon-reload
```

---

# Step 3: Start the Service

```bash
sudo systemctl start my-service
```

Verify that it is running.

```bash
systemctl status my-service
```

Example output:

```
● my-service.service - My Background Service
     Loaded: loaded
     Active: active (running)
```

---

# Step 4: Enable the Service at Boot

To automatically start the service whenever the system boots:

```bash
sudo systemctl enable my-service
```

---

# Step 5: Verify Boot Configuration

Check whether the service is enabled.

```bash
systemctl is-enabled my-service
```

Output:

```
enabled
```

---

# Step 6: View Logs

Systemd automatically captures stdout and stderr.

View all logs:

```bash
journalctl -u my-service
```

Follow logs in real time:

```bash
journalctl -u my-service -f
```

---

# Common Commands

## Start

```bash
sudo systemctl start my-service
```

## Stop

```bash
sudo systemctl stop my-service
```

## Restart

```bash
sudo systemctl restart my-service
```

## Reload Service Definition

```bash
sudo systemctl daemon-reload
```

## Check Status

```bash
systemctl status my-service
```

## Enable at Boot

```bash
sudo systemctl enable my-service
```

## Disable at Boot

```bash
sudo systemctl disable my-service
```

---

# Understanding the Service File

## `[Unit]`

```ini
[Unit]
Description=My Background Service
After=network.target
```

### Description

A human-readable description shown in `systemctl status`.

### After

Controls the startup order.

This tells systemd to start the service **after** networking has started.

---

## `[Service]`

### Type

```ini
Type=simple
```

Indicates that the process runs continuously in the foreground.

Do **not** append `&` to your script.

---

### ExecStart

```ini
ExecStart=/usr/local/bin/my-script.sh
```

The command executed by systemd.

Arguments can be passed normally.

```ini
ExecStart=/usr/local/bin/my-script.sh config.json
```

---

### WorkingDirectory

```ini
WorkingDirectory=/home/user
```

Sets the current working directory before executing the command.

It affects only **relative paths**.

For example:

```bash
cat config.json
```

will look for

```
/home/user/config.json
```

Absolute paths are unaffected.

---

### User

```ini
User=user
```

Runs the service as the specified user instead of root.

---

### Restart

```ini
Restart=always
```

Automatically restarts the service regardless of why it stopped.

Other options include:

| Option | Behavior |
|---------|----------|
| `no` | Never restart |
| `on-failure` | Restart only if the process exits with an error |
| `always` | Always restart |
| `unless-stopped` | Restart unless manually stopped |

---

### RestartSec

```ini
RestartSec=5
```

Waits five seconds before restarting the service.

This helps avoid rapid restart loops.

---

## `[Install]`

```ini
[Install]
WantedBy=multi-user.target
```

Determines which target starts the service when it is enabled.

Enabling the service:

```bash
sudo systemctl enable my-service
```

creates the necessary symlink so it starts automatically during boot.

---

# Logging

It is recommended to let systemd manage your logs.

View logs using:

```bash
journalctl -u my-service
```

If your script writes to its own log file:

```bash
echo "Started" >> /var/log/my-service.log
```

the log location is completely independent of `WorkingDirectory`.

---

# Service Lifecycle

```text
Boot
 │
 ▼
systemd starts
 │
 ▼
network.target reached
 │
 ▼
my-service.service starts
 │
 ▼
ExecStart runs
 │
 ▼
Script runs continuously
 │
 ├──────────────┐
 │              │
 │ Crashes      │
 │              │
 ▼              │
Restart=always  │
 │              │
 ▼              │
Wait 5 seconds  │
 │              │
 └──────────────┘
```

---

# Best Practices

- Keep the process running in the foreground.
- Do not use `nohup`.
- Do not use `screen` or `tmux`.
- Do not append `&` to commands.
- Use `journalctl` for logging.
- Use `Restart=always` for long-running services.
- Use `User=` instead of running as `root` whenever possible.

---

# References

- `man systemd.service`
- `man systemctl`
- `man journalctl`

# Roadmap.sh Project
```
https://roadmap.sh/projects/dummy-systemd-service
```
