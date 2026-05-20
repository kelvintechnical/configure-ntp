# Configure NTP Time Source (RHEL 9)
### RHCSA EX200 Lab | Part of [linux-ops-mastery](https://github.com/kelvintechnical/linux-ops-mastery)
> Configure chronyd to use a specific NTP server, verify synchronization is active, and ensure the config persists across reboots.

![RHCSA](https://img.shields.io/badge/RHCSA-EX200-EE0000?style=flat&logo=redhat&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-System_Time-blue)

---

## 📋 Scenario

On **Node1**, configure the system to fetch time from `utility.ntp.org`. Ensure time synchronization is active, the configuration persists across reboots, and verify the system is using the specified NTP source.

---

## 🎯 Requirements

1. Configure `chronyd` to use `utility.ntp.org` as the NTP source.
2. Remove or comment out existing default NTP servers.
3. Restart `chronyd` to apply the change.
4. Verify the system is syncing from `utility.ntp.org`.

---

## 📚 Command Decision Map

| Lab Phrase | Question Being Asked | Tool |
|------------|---------------------|------|
| "Fetch time from utility.ntp.org" | Where does chronyd get its config? | `/etc/chrony.conf` |
| "Persists across reboots" | Where is the config stored? | `/etc/chrony.conf` — file-based, auto-loaded |
| "Verify using specified source" | How do I confirm NTP sources? | `chronyc sources` |
| "Synchronization active" | How do I check sync status? | `timedatectl status` |

---

## 🧠 Big Concept — chrony.conf

`chronyd` reads its NTP server list from `/etc/chrony.conf` at startup. The key directive is `server`:

```
server utility.ntp.org iburst
```

- `server` — specifies an NTP server to sync from
- `iburst` — sends a burst of packets on first contact for faster initial sync

By default RHEL AMIs use AWS's internal time server (`169.254.169.123`). This lab replaces that with a specific server.

---

## Step 1 — Edit chrony.conf

```bash
sudo vi /etc/chrony.conf
```

Find and comment out existing `server` or `pool` lines, then add the new server:

```bash
# Comment out existing servers
sudo sed -i 's/^server/#server/g' /etc/chrony.conf
sudo sed -i 's/^pool/#pool/g' /etc/chrony.conf

# Add the new NTP server
echo "server utility.ntp.org iburst" | sudo tee -a /etc/chrony.conf
```

---

## Step 2 — Restart chronyd

```bash
sudo systemctl restart chronyd
```

---

## Step 3 — Verify the NTP source

```bash
chronyc sources
```

**Expected output:**
```
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^* utility.ntp.org               2   6   377    23   +1ms  +/-  5ms
```

> `^*` = currently selected and syncing source. If you see `^?` wait 30–60 seconds and retry — `chronyd` needs time to reach the server.

**Confirm sync status:**
```bash
timedatectl status | grep -E "synchronized|NTP"
# Expected:
# System clock synchronized: yes
# NTP service: active
```

---

## 🧠 Key Concepts

| Concept | What it means |
|---------|--------------|
| `/etc/chrony.conf` | chronyd config file — defines NTP servers and behavior |
| `server X iburst` | Tells chronyd to use X as an NTP source |
| `pool X iburst` | Like server but resolves to multiple IPs for redundancy |
| `chronyc sources` | Live view of NTP sources and sync status |
| `^*` in sources | Currently selected active sync source |
| `^?` in sources | Unreachable — wait and retry |
| `iburst` | Faster initial sync — always include it |

---

## ⚠️ Pitfalls   

- **Not commenting out old servers** → chronyd uses all listed servers; old ones may take priority
- **Forgetting `iburst`** → initial sync takes much longer without it
- **Not restarting chronyd** → config changes don't apply until restart
- **`^?` in sources output** → not an error; just means chronyd hasn't reached the server yet — wait 60s
- **On EC2** → AWS blocks external NTP on port 123 by default; `utility.ntp.org` may not resolve; use `169.254.169.123` as fallback for testing

---

## ✅ Lab Checklist

- `/etc/chrony.conf` updated with `server utility.ntp.org iburst` ✓
- Old server/pool entries commented out ✓
- `chronyd` restarted ✓
- `chronyc sources` shows `^*` next to `utility.ntp.org` ✓
- `timedatectl status` shows `synchronized: yes` ✓

---

## 🔗 Related Labs

- [Configure Timezone and Time Synchronization](https://github.com/kelvintechnical/linux-ops-mastery/blob/master/01-system-management/configure-timezone.md)
- [Full RHCSA/RHCE Study Guide →](https://github.com/kelvintechnical/linux-ops-mastery)

---

## 👤 Author

**Kelvin R. Tobias** — [kelvinintech.com](https://kelvinintech.com) | [GitHub](https://github.com/kelvintechnical) | [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
