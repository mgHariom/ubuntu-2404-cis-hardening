# Automated CIS Benchmark & DISA STIG Hardening for Ubuntu 24.04 LTS (IaC)

OS

IaC

Compliance

Lynis Score-2f7d4f)

An **Infrastructure-as-Code (IaC)** security automation repository that provisions and hardens a fresh **Ubuntu 24.04 LTS** web server (running Nginx) to **CIS Ubuntu Linux 24.04 LTS Benchmark (Level 1 & Level 2)** and **DISA STIG** standards using **Vagrant** and **Ansible**.

Starting from a baseline Lynis Hardening Index of **56**, this idempotent Ansible role raises the security posture to **85 (+51.8%) with 0 warnings** in a single command—while keeping the primary Nginx web service and administrative SSH access intact.

---

## Audit Results & Metrics

| Metric | Fresh Ubuntu 24.04 VM | Hardened via Ansible IaC | Change / Impact |
| --- | --- | --- | --- |
| **Lynis Hardening Index** | `56` | **`85`** | **+29 points (+51.8%)** |
| **Critical Warnings** | `3+` | **`0`** | All critical findings remediated |
| **Attack Surface (Listening Ports)** | `22, 80, 111 (rpcbind), 5353 (avahi)` | **`22 (SSH), 80 (Nginx)`** | Unneeded network daemons purged |
| **Host Firewall (`UFW`)** | `Inactive` | **`Active (Default-Deny In/Routed)`** | Explicit allowlist (`22/tcp`, `80/tcp`) |
| **File Integrity & Auditing** | `None` | **`AIDE DB + auditd + acct + sysstat`** | Continuous syscall & FIM baseline |
| **Primary Workload (`Nginx`)** | `200 OK (Version Exposed)` | **`200 OK (server_tokens off)`** | Zero downtime; server banner masked |

---

## Execution Architecture (DAG)

The project uses Vagrant’s `ansible_local` provisioner so anyone cloning the repository can reproduce the hardened environment using only **VirtualBox** and **Vagrant**—without requiring Ansible installed on the host OS.

```mermaid
graph TD
    %% Provisioning Stage
    A["Vagrantfile<br/>(bento/ubuntu-24.04 + VirtualBox)"] --> B["Shell Bootstrap<br/>(Install nginx, lynis, ansible)"]
    B --> C["ansible/site.yml<br/>(Role: cis_hardening)"]

    %% Sequential CIS Hardening Tasks
    C --> D["01_initial.yml<br/>(C1–C7: Updates, modprobe fs, /dev/shm, GRUB, sysctl process, banners)"]
    D --> E["02_services.yml<br/>(C8–C11: Purge rpcbind/avahi/telnet/ftp, Nginx tokens, Postfix, cron, compilers)"]
    E --> F["03_network.yml<br/>(C12–C13: sysctl network, modprobe net, UFW default-deny firewall)"]
    F --> G["04_access.yml<br/>(C14–C19: /run/sshd, SSH lockdown, sudoers, su wheel, pwquality, Fail2ban, umask)"]
    G --> H["05_logging.yml<br/>(C20–C23: journald persistent, auditd rules, AIDE DB init, acct/sysstat, shadow perms)"]
    H --> I["06_stig.yml<br/>(S1–S3: Mask ctrl-alt-del, maxlogins 10, vlock)"]

    %% Asynchronous Handlers
    D -.->|notify| H1["Handler: Reload sysctl"]
    E -.->|notify| H2["Handler: Reload nginx"]
    F -.->|notify| H1
    G -.->|notify| H3["Handler: Restart ssh"]
    H -.->|notify| H4["Handler: Restart journald & Load auditd rules"]

    %% Final Verification & Evidence
    I & H1 & H2 & H3 & H4 --> J["Audit & Verification<br/>(Lynis Score: 56 → 85 | 0 Warnings | Nginx 200 OK)"]
```

---

## Repository Structure

```
ubuntu-2404-cis-iac/
├── README.md                          # Project documentation, metrics, & visual evidence
├── Vagrantfile                        # Provisions Ubuntu 24.04 VM (3GB RAM, virtio NAT) & triggers Ansible
├── .gitattributes                     # Enforces Unix (LF) line endings across templates/scripts
├── .gitignore                         # Excludes .vagrant/, *.box, *.ova, and retry files
│
├── ansible/
│   ├── site.yml                       # Master playbook targeting the cis_hardening role
│   ├── group_vars/
│   │   └── all.yml                    # Configurable variables (SSH user, ports, password policy, timeouts)
│   └── roles/
│       └── cis_hardening/
│           ├── tasks/
│           │   ├── main.yml           # Orchestrates all 6 benchmark sections in dependency order
│           │   ├── 01_initial.yml     # CIS Sec 1: Patching, modprobe fs, /dev/shm, GRUB, ASLR, banners
│           │   ├── 02_services.yml    # CIS Sec 2: Service removal, Nginx/Postfix hardening, cron, compilers
│           │   ├── 03_network.yml     # CIS Sec 3 & 4: Kernel sysctl network params, modprobe net, UFW
│           │   ├── 04_access.yml      # CIS Sec 5: OpenSSH lockdown, sudoers, PAM/pwquality, Fail2ban, umask
│           │   ├── 05_logging.yml     # CIS Sec 6 & 7: journald, auditd rules, AIDE init, shadow permissions
│           │   └── 06_stig.yml        # DISA STIG: Ctrl-Alt-Del mask, maxlogins 10, vlock
│           ├── handlers/
│           │   └── main.yml           # Event-driven handlers (sysctl, ssh, nginx, journald, augenrules)
│           └── templates/
│               ├── 10-cis-sshd.conf.j2
│               └── 50-cis-identity.rules.j2
│
├── docs/
│   └── cis-exceptions.md              # Risk-based documentation for intentionally excluded controls
│
└── audit-evidence/
    └── screenshots/                   # Visual verification captures
```

---

## Security Controls Implemented

| CIS / STIG Domain | Task File | Key Controls Automated |
| --- | --- | --- |
| **1. Initial Setup** | `01_initial.yml` | Unattended security upgrades, `debsums`, residual package purge, unused filesystem blacklisting (`cramfs`, `freevxfs`, `hfs`, `hfsplus`, `jffs2`, `usb-storage`), `/dev/shm` (`nodev,nosuid,noexec`), GRUB permissions (`0600`), ASLR (`randomize_va_space=2`), `ptrace_scope=1`, `kptr_restrict=2`, BPF JIT hardening, core dump disabling, legal warning banners (`/etc/issue`, `/etc/issue.net`). |
| **2. Services & Compilers** | `02_services.yml` | Purged `rpcbind`, `avahi-daemon`, `telnet`, and `ftp` clients; masked Nginx version tokens (`server_tokens off`); masked Postfix banner & disabled `VRFY`; restricted `/etc/crontab` (`0600`), cron directories (`0700`), and compiler binaries (`gcc`, `g++`, `as`) to `root` (`0700`). |
| **3. Network & 4. Firewall** | `03_network.yml` | Disabled IP forwarding, ICMP redirects, and source routing; enabled TCP SYN cookies, reverse-path filtering (`rp_filter=1`), and martian packet logging; blacklisted uncommon protocols (`dccp`, `tipc`, `rds`, `sctp`); enforced UFW default-deny incoming/routed policies with explicit allow rules for `22/tcp` and `80/tcp`. |
| **5. Access Control & PAM** | `04_access.yml` | Hardened OpenSSH (`PermitRootLogin no`, `MaxAuthTries 3`, `MaxSessions 2`, `LogLevel VERBOSE`, `DisableForwarding yes`, `AllowUsers`); configured accountable `sudo` (`use_pty`, `/var/log/sudo.log`, `timestamp_timeout=15`); restricted `su` via empty `sugroup` (`pam_wheel`); enforced `pam_pwquality` (`minlen=14`, `minclass=3`), password aging (`365` days), `UMASK 027`, `TMOUT=900`, and `fail2ban`. |
| **6. Logging & 7. Maintenance** | `05_logging.yml` | Configured persistent & compressed `systemd-journald`; deployed `auditd` watch rules for `/etc/passwd`, `/etc/shadow`, `/etc/group`, `/etc/gshadow`, and `/etc/sudoers*`; initialized AIDE cryptographic file integrity database; enabled `acct` and `sysstat`; enforced `0640` `root:shadow` permissions on shadow files. |
| **DISA STIG Samples** | `06_stig.yml` | Masked `ctrl-alt-del.target` against unauthenticated console reboots, capped concurrent logins (`maxlogins 10`), and installed `vlock` for terminal session locking. |

---

## Quick Start

### Prerequisites

- VirtualBox (7.x)
- Vagrant (2.4+)

### 1. Clone & Provision the Hardened Server

```bash
git clone https://github.com/<your-username>/ubuntu-2404-cis-iac.git
cd ubuntu-2404-cis-iac
vagrant up
```

*(Note: Initial provisioning takes ~4–6 minutes as it applies full system updates and initializes the AIDE file integrity database.)*

### 2. Verify Hardening Score & Web Service Availability

```bash
# Check the Lynis Hardening Index inside the VM
vagrant ssh -c "sudo lynis audit system --quick | grep -E 'Hardening index|Warnings'"

# Confirm the Nginx web service remains accessible on forwarded host port 8080
curl.exe -sI http://127.0.0.1:8080
```

### 3. Tear Down

```bash
vagrant destroy -f
```

---

## Documented CIS Exceptions (Risk-Based Deviations)

In production environments, blind compliance can break critical OS functionality. The following controls were intentionally excluded and documented in `docs/cis-exceptions.md`:

1. **`squashfs` Kernel Module (`C2`):** Kept enabled because Ubuntu 24.04 relies on `squashfs` mounts for Snap packages (`snapd`, `canonical-livepatch`). *Compensating control:* `usb-storage` disabled and AppArmor profiles enforced.
2. **Separate `/tmp`, `/var`, `/home` Partitions (`C3`):** Partition layout is fixed at base box build time. *Compensating control:* `/dev/shm` hardened with `nodev,nosuid,noexec`, `libpam-tmpdir` enabled, and `journald` log compression/rotation enforced.
3. **Default-Deny Outbound Firewall (`C13`):** Kept outbound traffic permitted to avoid breaking `apt` security updates, DNS, and NTP without complex egress rules. *Compensating control:* Perimeter egress filtering and `auditd` process/syscall monitoring.

---

## Visual Audit Evidence

### 1. Post-Hardening Lynis Audit (`Hardening index : 85`, `0 Warnings`)
![Lynis Hardening Score 85](audit-evidence/screenshots/03-lynis-hardened-score-85.png)

### 2. Firewall, SSH Lockdown & Service Health Verification
![UFW and SSH Verification](audit-evidence/screenshots/04-ufw-ssh-access-controls.png)
![Nginx Web Service Healthy](audit-evidence/screenshots/06-nginx-web-service-healthy.png)