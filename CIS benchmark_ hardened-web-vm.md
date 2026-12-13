# hardened-web-vm: CIS Ubuntu 24.04 scan

Level 1 Server profile (marked DRAFT in the report) · SCAP Security Guide 0.1.76, OpenSCAP 1.3.9 · scanned 13 Dec 2026, 18:27–18:30 IST

Compliance score

77.91%

XCCDF weighted score

Failed rules

75

65 medium · 2 low · 5 unrated

High severity fails

3

see Start here

Passed rules

225

75% of 300 pass or fail

356 rules in total: 225 passed, 75 failed, 10 not checked, 46 not applicable.

## Results by CIS section

Failed Passed Not checked Select a row to filter

Right column: failed / assessed. Not-applicable rules are left out.

## Start here

1. **Empty passwords allowed** (5.3.3.4.1). Remove `nullok` from the PAM files.
2. **No time sync running** (2.3.1.1). `systemd-timesyncd` is inactive.
3. **No boot loader password** (1.4.1). Set a GRUB superuser password.
4. **Mail port open to the network** (2.1.21, medium). Postfix listens on all addresses.

## What the 75 fails need

This grouping is my reading of the scan evidence, not part of the report.

## Failed rules

Showing 75 of 75, highest severity first. Open a row for details.

high 1.4.1 Set Boot Loader Password in grub2 Fix on the host

No GRUB password hash in user.cfg or grub.cfg.

Rule guidance: The grub2 boot loader should have a superuser account and password protection enabled to protect boot-time settings. Since plaintext passwords are a security risk, generate a hash for the password by running the following command: # grub2-mkpasswd-pbkdf2 When prompted, enter the password that was selected. Using the hash from the output, modify the /etc/grub.d/40_custom file with the following content: set superusers…

CIS 1.4.1 · grub2_password

high 2.3.1.1 Enable systemd_timesyncd Service Fix on the host

systemd-timesyncd is installed but inactive.

Rule guidance: The systemd_timesyncd service can be enabled with the following command: $ sudo systemctl enable systemd_timesyncd.service

CIS 2.3.1.1 · service_timesyncd_enabled

high 5.3.3.4.1 Prevent Login to Accounts With Empty Password Fix on the host

nullok is present on the pam_unix line in /etc/pam.d/common-auth.

Rule guidance: If an account is configured for password authentication but does not have an assigned password, it may be possible to log into the account without authentication. Remove any instances of the nullok in /etc/pam.d/common-{password,auth,account,session,session-noninteractive} to prevent logins with empty passwords.

CIS 5.3.3.4.1 · no_empty_passwords_unix

medium 1.3.1.2 Ensure AppArmor is enabled in the bootloader configuration Fix on the host

Rule guidance: Configure AppArmor to be enabled at boot time and verify that it has not been overwritten by the bootloader boot parameters. Note: This recommendation is designed around the grub bootloader, if LILO or another bootloader is in use in your environment, enact equivalent settings.

CIS 1.3.1.2 · grub2_enable_apparmor

medium 1.3.1.3 All AppArmor Profiles are in enforce or complain mode Fix on the host

Rule guidance: AppArmor profiles define what resources applications are able to access. To set all profiles to either enforce or complain mode run the following command to set all profiles to enforce mode: $ sudo aa-enforce /etc/apparmor.d/\* run the following command to set all profiles to complain mode: $ sudo aa-complain /etc/apparmor.d/\* To list unconfined processes run the following command: $ sudo apparmor_status | grep proces…

CIS 1.3.1.3 · all_apparmor_profiles_in_enforce_complain_mode

medium 2.1.13 Uninstall rsync Package Fix on the host

Check nothing uses rsync (Vagrant synced folders can).

Rule guidance: The rsyncd service can be used to synchronize files between systems over network links. The rsync package can be removed with the following command: $ apt-get remove rsync

CIS 2.1.13 · package_rsync_removed

medium 2.1.13 Ensure rsyncd service is disabled Fix on the host

Check nothing uses rsync (Vagrant synced folders can).

Rule guidance: The rsyncd service can be disabled with the following command: $ sudo systemctl mask --now rsyncd.service

CIS 2.1.13 · service_rsyncd_disabled

medium 2.1.21 Disable Postfix Network Listening Fix on the host

Postfix is listening on 0.0.0.0:25 and \[::\]:25. Set inet_interfaces = loopback-only.

Rule guidance: Edit the file /etc/postfix/main.cf to ensure that only the following inet_interfaces line appears: inet_interfaces = loopback-only

CIS 2.1.21 · postfix_network_listening_disabled

medium 2.1.21 Ensure Mail Transfer Agent is not Listening on any non-loopback Address Fix on the host

Postfix is listening on 0.0.0.0:25 and \[::\]:25. Set inet_interfaces = loopback-only.

Rule guidance: Mail Transfer Agents (MTA), such as sendmail and Postfix, are used to listen for incoming mail and transfer the messages to the appropriate user or mail server. If the system is not intended to be a mail server, it is recommended that the MTA be configured to only process local mail.

CIS 2.1.21 · has_nonlocal_mta

medium 2.3.1.1 Ensure a Single Time Synchronization Service is in Use Fix on the host

The check did not find exactly one active time service.

Rule guidance: The system must have exactly one active time synchronization service to avoid conflicts and ensure consistent time synchronization. Only one of the following services should be enabled and active at any time: chrony - A versatile NTP implementation systemd-timesyncd - A lightweight NTP client Having zero active time synchronization services leaves the system without accurate time synchronization, while having multipl…

CIS 2.3.1.1 · ntp_single_service_active

medium 2.3.2.1 Configure Systemd Timesyncd Servers Fix on the host

Rule guidance: systemd-timesyncd is a daemon that has been added for synchronizing the system clock across the network. The systemd-timesyncd daemon implements: - Implements an SNTP client - Runs with minimal privileges - Saves the current clock to disk every time a new NTP sync has been acquired - Is hooked up with networkd to only operate when network connectivity is available Add or edit server or pool lines to /etc/systemd/time…

CIS 2.3.2.1 · service_timesyncd_configured

medium 2.4.1.2 Ensure that /etc/cron.allow exists Fix on the host

Rule guidance: The file /etc/cron.allow should exist and should be used instead of /etc/cron.deny .

CIS 2.4.1.2 · file_cron_allow_exists

medium 3.3.1 Disable Kernel Parameter for IPv6 Forwarding Load or persist kernel settings

The live value is already 0. Add it to a file in /etc/sysctl.d so it persists.

Rule guidance: To set the runtime status of the net.ipv6.conf.all.forwarding kernel parameter, run the following command: $ sudo sysctl -w net.ipv6.conf.all.forwarding=0 To make sure that the setting is persistent, add the following line to a file in the directory /etc/sysctl.d : net.ipv6.conf.all.forwarding = 0

CIS 3.3.1 · sysctl_net_ipv6_conf_all_forwarding

medium 3.3.2 Disable Kernel Parameter for Sending ICMP Redirects on all IPv4 Interfaces Load or persist kernel settings

60-cis-network.conf has the right value but the live value differs. Run sysctl --system and rescan.

Rule guidance: To set the runtime status of the net.ipv4.conf.all.send_redirects kernel parameter, run the following command: $ sudo sysctl -w net.ipv4.conf.all.send_redirects=0 To make sure that the setting is persistent, add the following line to a file in the directory /etc/sysctl.d : net.ipv4.conf.all.send_redirects = 0

CIS 3.3.2 · sysctl_net_ipv4_conf_all_send_redirects

medium 3.3.2 Disable Kernel Parameter for Sending ICMP Redirects on all IPv4 Interfaces by Default Load or persist kernel settings

60-cis-network.conf has the right value but the live value differs. Run sysctl --system and rescan.

Rule guidance: To set the runtime status of the net.ipv4.conf.default.send_redirects kernel parameter, run the following command: $ sudo sysctl -w net.ipv4.conf.default.send_redirects=0 To make sure that the setting is persistent, add the following line to a file in the directory /etc/sysctl.d : net.ipv4.conf.default.send_redirects = 0

CIS 3.3.2 · sysctl_net_ipv4_conf_default_send_redirects

medium 3.3.6 Disable Kernel Parameter for Accepting Secure ICMP Redirects on all IPv4 Interfaces Load or persist kernel settings

60-cis-network.conf has the right value but the live value differs. Run sysctl --system and rescan.

Rule guidance: To set the runtime status of the net.ipv4.conf.all.secure_redirects kernel parameter, run the following command: $ sudo sysctl -w net.ipv4.conf.all.secure_redirects=0 To make sure that the setting is persistent, add the following line to a file in the directory /etc/sysctl.d : net.ipv4.conf.all.secure_redirects = 0

CIS 3.3.6 · sysctl_net_ipv4_conf_all_secure_redirects

medium 3.3.6 Configure Kernel Parameter for Accepting Secure Redirects By Default Load or persist kernel settings

60-cis-network.conf has the right value but the live value differs. Run sysctl --system and rescan.

Rule guidance: To set the runtime status of the net.ipv4.conf.default.secure_redirects kernel parameter, run the following command: $ sudo sysctl -w net.ipv4.conf.default.secure_redirects=0 To make sure that the setting is persistent, add the following line to a file in the directory /etc/sysctl.d : net.ipv4.conf.default.secure_redirects = 0

CIS 3.3.6 · sysctl_net_ipv4_conf_default_secure_redirects

medium 3.3.7 Enable Kernel Parameter to Use Reverse Path Filtering on all IPv4 Interfaces Load or persist kernel settings

10-network-security.conf sets 2 and 60-cis-network.conf sets 1. Remove the conflict, then run sysctl --system.

Rule guidance: To set the runtime status of the net.ipv4.conf.all.rp_filter kernel parameter, run the following command: $ sudo sysctl -w net.ipv4.conf.all.rp_filter=1 To make sure that the setting is persistent, add the following line to a file in the directory /etc/sysctl.d : net.ipv4.conf.all.rp_filter = 1

CIS 3.3.7 · sysctl_net_ipv4_conf_all_rp_filter

medium 3.3.7 Enable Kernel Parameter to Use Reverse Path Filtering on all IPv4 Interfaces by Default Load or persist kernel settings

10-network-security.conf sets 2 and 60-cis-network.conf sets 1. Remove the conflict, then run sysctl --system.

Rule guidance: To set the runtime status of the net.ipv4.conf.default.rp_filter kernel parameter, run the following command: $ sudo sysctl -w net.ipv4.conf.default.rp_filter=1 To make sure that the setting is persistent, add the following line to a file in the directory /etc/sysctl.d : net.ipv4.conf.default.rp_filter = 1

CIS 3.3.7 · sysctl_net_ipv4_conf_default_rp_filter

medium 3.3.8 Disable Kernel Parameter for Accepting Source-Routed Packets on all IPv6 Interfaces Load or persist kernel settings

The live value is already 0. Add it to a file in /etc/sysctl.d so it persists.

Rule guidance: To set the runtime status of the net.ipv6.conf.all.accept_source_route kernel parameter, run the following command: $ sudo sysctl -w net.ipv6.conf.all.accept_source_route=0 To make sure that the setting is persistent, add the following line to a file in the directory /etc/sysctl.d : net.ipv6.conf.all.accept_source_route = 0

CIS 3.3.8 · sysctl_net_ipv6_conf_all_accept_source_route

medium 3.3.8 Disable Kernel Parameter for Accepting Source-Routed Packets on IPv6 Interfaces by Default Load or persist kernel settings

The live value is already 0. Add it to a file in /etc/sysctl.d so it persists.

Rule guidance: To set the runtime status of the net.ipv6.conf.default.accept_source_route kernel parameter, run the following command: $ sudo sysctl -w net.ipv6.conf.default.accept_source_route=0 To make sure that the setting is persistent, add the following line to a file in the directory /etc/sysctl.d : net.ipv6.conf.default.accept_source_route = 0

CIS 3.3.8 · sysctl_net_ipv6_conf_default_accept_source_route

medium 3.3.8 Disable Kernel Parameter for Accepting Source-Routed Packets on IPv4 Interfaces by Default Load or persist kernel settings

60-cis-network.conf has the right value but the live value differs. Run sysctl --system and rescan.

Rule guidance: To set the runtime status of the net.ipv4.conf.default.accept_source_route kernel parameter, run the following command: $ sudo sysctl -w net.ipv4.conf.default.accept_source_route=0 To make sure that the setting is persistent, add the following line to a file in the directory /etc/sysctl.d : net.ipv4.conf.default.accept_source_route = 0

CIS 3.3.8 · sysctl_net_ipv4_conf_default_accept_source_route

medium 3.3.11 Configure Accepting Router Advertisements on All IPv6 Interfaces Load or persist kernel settings

60-cis-network.conf has the right value but the live value differs. Run sysctl --system and rescan.

Rule guidance: To set the runtime status of the net.ipv6.conf.all.accept_ra kernel parameter, run the following command: $ sudo sysctl -w net.ipv6.conf.all.accept_ra=0 To make sure that the setting is persistent, add the following line to a file in the directory /etc/sysctl.d : net.ipv6.conf.all.accept_ra = 0

CIS 3.3.11 · sysctl_net_ipv6_conf_all_accept_ra

medium 3.3.11 Disable Accepting Router Advertisements on all IPv6 Interfaces by Default Load or persist kernel settings

60-cis-network.conf has the right value but the live value differs. Run sysctl --system and rescan.

Rule guidance: To set the runtime status of the net.ipv6.conf.default.accept_ra kernel parameter, run the following command: $ sudo sysctl -w net.ipv6.conf.default.accept_ra=0 To make sure that the setting is persistent, add the following line to a file in the directory /etc/sysctl.d : net.ipv6.conf.default.accept_ra = 0

CIS 3.3.11 · sysctl_net_ipv6_conf_default_accept_ra

medium 4.3.2 Remove ufw Package Decide or record an exception

Use one firewall. Load and test its rules before removing another.

Rule guidance: The ufw package can be removed with the following command: $ apt-get remove ufw

CIS 4.3.2, 4.4.1.3 · package_ufw_removed

medium 4.3.9 Verify nftables Service is Enabled Decide or record an exception

Use one firewall. Load and test its rules before removing another.

Rule guidance: The nftables service allows for the loading of nftables rulesets during boot, or starting on the nftables service The nftables service can be enabled with the following command: $ sudo systemctl enable nftables.service

CIS 4.3.9 · service_nftables_enabled

medium 4.4.1.1 Install iptables-persistent Package Decide or record an exception

Use one firewall. Load and test its rules before removing another.

Rule guidance: The iptables-persistent package can be installed with the following command: $ apt-get install iptables-persistent

CIS 4.4.1.1 · package_iptables-persistent_installed

medium 5.1.1 Verify Permissions on SSH Server config file Fix on the host

Rule guidance: To properly set the permissions of /etc/ssh/sshd_config , run the command: $ sudo chmod 0600 /etc/ssh/sshd_config

CIS 5.1.1 · file_permissions_sshd_config

medium 5.1.6 Use Only Strong Ciphers Fix on the host

Rule guidance: Limit the ciphers to strong algorithms. Counter (CTR) mode is also preferred over cipher-block chaining (CBC) mode. The following line in /etc/ssh/sshd_config demonstrates use of those ciphers: Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr The man page sshd_config(5) contains a list of supported ciphers.

CIS 5.1.6 · sshd_use_strong_ciphers

medium 5.1.7 Set SSH Client Alive Count Max Fix on the host

Values are set in sshd_config.d/10-cis-hardening.conf. Compare them with the rule text and sshd -T.

Rule guidance: The SSH server sends at most ClientAliveCountMax messages during a SSH session and waits for a response from the SSH client. The option ClientAliveInterval configures timeout after each ClientAliveCountMax message. If the SSH server does not receive a response from the client, then the connection is considered unresponsive and terminated. For SSH earlier than v8.2, a ClientAliveCountMax value of 0 causes a timeout pr…

CIS 5.1.7 · sshd_set_keepalive

medium 5.1.7 Set SSH Client Alive Interval Fix on the host

Values are set in sshd_config.d/10-cis-hardening.conf. Compare them with the rule text and sshd -T.

Rule guidance: SSH allows administrators to set a network responsiveness timeout interval. After this interval has passed, the unresponsive client will be automatically logged out. To set this timeout interval, edit the following line in /etc/ssh/sshd_config as follows: ClientAliveInterval 300 The timeout interval is given in seconds. For example, have a timeout of 10 minutes, set interval to 600. If a shorter timeout has already b…

CIS 5.1.7 · sshd_set_idle_timeout

medium 5.1.12 Use Only Strong Key Exchange algorithms Fix on the host

Rule guidance: Limit the Key Exchange to strong algorithms. The following line in /etc/ssh/sshd_config demonstrates use of those: KexAlgorithms sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group-exchange-sha256,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512,diffie-hellman-group14-sha256

CIS 5.1.12 · sshd_use_strong_kex

medium 5.1.15 Use Only Strong MACs Fix on the host

Rule guidance: Limit the MACs to strong hash algorithms. The following line in /etc/ssh/sshd_config demonstrates use of those MACs: MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,hmac-sha2-512,hmac-sha2-256

CIS 5.1.15 · sshd_use_strong_macs

medium 5.3.2.2 Ensure pam_faillock module is enabled Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: The pam_faillock.so module maintains a list of failed authentication attempts per user during a specified interval and locks the account in case there were more than the configured number of consecutive failed authentications (this is defined by the deny parameter in the faillock configuration). It stores the failure records into per-user files in the tally directory.

CIS 5.3.2.2 · accounts_passwords_pam_faillock_enabled

medium 5.3.2.4 Verify pam_pwhistory module is activated Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: The pam_pwhistory.so module is part of the Pluggable Authentication Modules (PAM) framework designed to increase password security. It works by storing a history of previously used passwords for each user, ensuring users cannot alternate between the same passwords too frequently. This module is incompatible with Kerberos. Furthermore, its usage with NIS or LDAP is generally impractical, as other machines can not acce…

CIS 5.3.2.4 · accounts_password_pam_pwhistory_enabled

medium 5.3.3.1.1 Lock Accounts After Failed Password Attempts Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: This rule configures the system to lock out accounts after a number of incorrect login attempts using pam_faillock.so . pam_faillock.so module requires multiple entries in pam files. These entries must be carefully defined to work as expected. Ensure that the file /etc/security/faillock.conf contains the following entry: deny = \<count> Where count should be less than or equal to 4 and greater than 0.

CIS 5.3.3.1.1 · accounts_passwords_pam_faillock_deny

medium 5.3.3.1.2 Set Lockout Time for Failed Password Attempts Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: This rule configures the system to lock out accounts during a specified time period after a number of incorrect login attempts using pam_faillock.so . Ensure that the file /etc/security/faillock.conf contains the following entry: unlock_time=\<interval-in-seconds> where interval-in-seconds is 900 or greater. pam_faillock.so module requires multiple entries in pam files. These entries must be carefully defined to work …

CIS 5.3.3.1.2 · accounts_passwords_pam_faillock_unlock_time

medium 5.3.3.2.1 Ensure PAM Enforces Password Requirements - Minimum Different Characters Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: The pam_pwquality module's difok parameter sets the number of characters in a password that must not be present in and old password during a password change. Modify the difok setting in /etc/security/pwquality.conf to equal 2 to require differing characters when changing passwords.

CIS 5.3.3.2.1 · accounts_password_pam_difok

medium 5.3.3.2.3 Ensure PAM Enforces Password Requirements - Minimum Digit Characters Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: The pam_pwquality module's dcredit parameter controls requirements for usage of digits in a password. When set to a negative number, any password will be required to contain that many digits. When set to a positive number, pam_pwquality will grant +1 additional length credit for each digit. Modify the dcredit setting in /etc/security/pwquality.conf to require the use of a digit in passwords.

CIS 5.3.3.2.3 · accounts_password_pam_dcredit

medium 5.3.3.2.3 Ensure PAM Enforces Password Requirements - Minimum Lowercase Characters Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: The pam_pwquality module's lcredit parameter controls requirements for usage of lowercase letters in a password. When set to a negative number, any password will be required to contain that many lowercase characters. When set to a positive number, pam_pwquality will grant +1 additional length credit for each lowercase character. Modify the lcredit setting in /etc/security/pwquality.conf to require the use of a lowerc…

CIS 5.3.3.2.3 · accounts_password_pam_lcredit

medium 5.3.3.2.3 Ensure PAM Enforces Password Requirements - Minimum Different Categories Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: The pam_pwquality module's minclass parameter controls requirements for usage of different character classes, or types, of character that must exist in a password before it is considered valid. For example, setting this value to three (3) requires that any password must have characters from at least three different categories in order to be approved. The default value is zero (0), meaning there are no required classe…

CIS 5.3.3.2.3 · accounts_password_pam_minclass

medium 5.3.3.2.3 Ensure PAM Enforces Password Requirements - Minimum Special Characters Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: The pam_pwquality module's ocredit= parameter controls requirements for usage of special (or "other") characters in a password. When set to a negative number, any password will be required to contain that many special characters. When set to a positive number, pam_pwquality will grant +1 additional length credit for each special character. Modify the ocredit setting in /etc/security/pwquality.conf to equal -1 to requ…

CIS 5.3.3.2.3 · accounts_password_pam_ocredit

medium 5.3.3.2.3 Ensure PAM Enforces Password Requirements - Minimum Uppercase Characters Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: The pam_pwquality module's ucredit= parameter controls requirements for usage of uppercase letters in a password. When set to a negative number, any password will be required to contain that many uppercase characters. When set to a positive number, pam_pwquality will grant +1 additional length credit for each uppercase character. Modify the ucredit setting in /etc/security/pwquality.conf to require the use of an uppe…

CIS 5.3.3.2.3 · accounts_password_pam_ucredit

medium 5.3.3.2.5 Limit the maximum number of sequential characters in passwords Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: The pwquality maxsequence setting defines the maximum allowable length for consecutive character sequences in a new password. Such sequences can be, e.g., 123 or abc. If the value is set to 0, this check will be turned off. Note: Passwords that consist mainly of such sequences are unlikely to meet the simplicity criteria unless the sequence constitutes only a small portion of the overall password.

CIS 5.3.3.2.5 · accounts_password_pam_maxsequence

medium 5.3.3.2.7 Ensure PAM Enforces Password Requirements - Enforcing Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: Verify that the operating system uses "pwquality" to enforce the password complexity rules. Verify the pwquality module is being enforced by operating system by running the following command: $ grep -i enforcing /etc/security/pwquality.conf enforcing = 1 If the value of "enforcing" is not "1" or the line is commented out, this is a finding.

CIS 5.3.3.2.7 · accounts_password_pam_enforcing

medium 5.3.3.2.8 Ensure PAM Enforces Password Requirements - Enforce for root User Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: The pam_pwquality module's enforce_for_root parameter controls requirements for enforcing password complexity for the root user. Enable the enforce_for_root setting in /etc/security/pwquality.conf to require the root user to use complex passwords.

CIS 5.3.3.2.8 · accounts_password_pam_enforce_root

medium 5.3.3.3.1 Limit Password Reuse Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: Do not allow users to reuse recent passwords. This can be accomplished by using the remember option for the pam_pwhistory PAM modules. In the file /etc/pam.d/common-password , make sure the parameters remember and use_authtok are present, and that the value for the remember parameter is 24 or greater. For example: password requisite pam_pwhistory.so ...existing_options... remember= 24 use_authtok The DoD STIG require…

CIS 5.3.3.3.1 · accounts_password_pam_pwhistory_remember

medium 5.3.3.3.2 Limit Password Reuse Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: Do not allow root to reuse recent passwords. This can be accomplished by using the enforce_for_root option for the pam_pwhistory PAM modules. In the file /etc/pam.d/common-password , make sure the parameters enforce_for_root is present.

CIS 5.3.3.3.2 · accounts_password_pam_pwhistory_enforce_root

medium 5.3.3.3.3 Enforce Password History with use_authtok Fix on the host

PAM change. Keep a root session open while testing.

Rule guidance: The use_authtok option ensures the pam_pwhistory module uses the new password provided by a previously stacked PAM module during password changes, rather than prompting the user again.

CIS 5.3.3.3.3 · accounts_password_pam_pwhistory_use_authtok

medium 5.4.1.1 Set Existing Passwords Maximum Age Fix on the host

Rule guidance: Configure non-compliant accounts to enforce a 365 -day maximum password lifetime restriction by running the following command: $ sudo chage -M 365 USER

CIS 5.4.1.1 · accounts_password_set_max_life_existing

medium 5.4.1.5 Set Account Expiration Following Inactivity Fix on the host

Rule guidance: To specify the number of days after a password expires (which signifies inactivity) until an account is permanently disabled, add or correct the following line in /etc/default/useradd : INACTIVE= 45 If a password is currently on the verge of expiration, then 45 day(s) remain(s) until the account is automatically disabled. However, if the password will not expire for another 60 days, then 60 days plus 45 day(s) could …

CIS 5.4.1.5 · account_disable_post_pw_expiration

medium 5.4.3.2 Set Interactive Session Timeout Fix on the host

Rule guidance: Setting the TMOUT option in /etc/profile ensures that all user sessions will terminate based on inactivity. The value of TMOUT should be exported and read only. The TMOUT setting in a file loaded by /etc/profile , e.g. /etc/profile.d/tmout.sh should read as follows: TMOUT= 900 readonly TMOUT export TMOUT

CIS 5.4.3.2 · accounts_tmout

medium 5.4.3.3 Ensure the Default Bash Umask is Set Correctly Fix on the host

Rule guidance: To ensure the default umask for users of the Bash shell is set properly, add or correct the umask setting in /etc/bash.bashrc to read as follows: umask 027

CIS 5.4.3.3 · accounts_umask_etc_bashrc

medium 6.1.2.1.1 Install systemd-journal-remote Package Decide or record an exception

Applies if logs go to a remote journal server. If another shipper is used, record an exception.

Rule guidance: Journald (via systemd-journal-remote ) supports the ability to send log events it gathers to a remote log host or to receive messages from remote hosts, thus enabling centralised log management.

CIS 6.1.2.1.1 · package_systemd-journal-remote_installed

medium 6.1.2.1.2 Configure systemd-journal-upload TLS parameters: ServerKeyFile, ServerCertificateFile and TrustedCertificateFile Decide or record an exception

Applies if logs go to a remote journal server. If another shipper is used, record an exception.

Rule guidance: Ubuntu 24.04 must offload rsyslog messages for networked systems in real time and offload standalone systems at least weekly

CIS 6.1.2.1.2 · systemd_journal_upload_server_tls

medium 6.1.2.1.2 Configure systemd-journal-upload URL Decide or record an exception

Applies if logs go to a remote journal server. If another shipper is used, record an exception.

Rule guidance: Ubuntu 24.04 must offload rsyslog messages for networked systems in real time and offload standalone systems at least weekly

CIS 6.1.2.1.2 · systemd_journal_upload_url

medium 6.1.2.1.3 Enable systemd-journal-upload Service Decide or record an exception

Applies if logs go to a remote journal server. If another shipper is used, record an exception.

Rule guidance: Ubuntu 24.04 must offload rsyslog messages for networked systems in real time and offload standalone systems at least weekly. The systemd-journal-upload service can be enabled with the following command: $ sudo systemctl enable systemd-journal-upload.service

CIS 6.1.2.1.3 · service_systemd-journal-upload_enabled

medium 6.1.2.2 Ensure journald ForwardToSyslog is disabled Decide or record an exception

The two ForwardToSyslog rules require opposite values, so only one can pass. Choose by whether rsyslog ships your logs.

Rule guidance: Data from journald should be kept in the confines of the service and not forwarded to other services.

CIS 6.1.2.2 · journald_disable_forward_to_syslog

medium 6.1.2.3 Ensure journald is configured to compress large log files Fix on the host

Rule guidance: The journald system can compress large log files to avoid fill the system disk.

CIS 6.1.2.3 · journald_compress

medium 6.1.2.4 Ensure journald is configured to write log files to persistent disk Fix on the host

Rule guidance: The journald system may store log files in volatile memory or locally on disk. If the logs are only stored in volatile memory they will we lost upon reboot.

CIS 6.1.2.4 · journald_storage

medium 6.1.3.3 Ensure journald is configured to send logs to rsyslog Decide or record an exception

The two ForwardToSyslog rules require opposite values, so only one can pass. Choose by whether rsyslog ships your logs.

Rule guidance: Data from journald may be stored in volatile memory or persisted locally. Utilities exist to accept remote export of journald logs.

CIS 6.1.3.3 · journald_forward_to_syslog

medium 6.3.1 Build and Test AIDE Database Fix on the host

Rule guidance: Run the following command to generate a new database: $ sudo aideinit By default, the database will be written to the file /var/lib/aide/aide.db.new . Storing the database, the configuration file /etc/aide.conf , and the binary /usr/bin/aide (or hashes of these files), in a secure location (such as on read-only media) provides additional assurance about their integrity. The newly-generated database can be installed a…

CIS 6.3.1 · aide_build_database

medium 7.1.5 Verify Permissions on shadow File Verify, likely false positive

The report shows rw-r----- with group GID 42 (normally shadow), which matches the fix it asks for. Confirm with stat before changing anything.

Rule guidance: To properly set the permissions of /etc/shadow , run the command: $ sudo chmod 0640 /etc/shadow

CIS 7.1.5 · file_permissions_etc_shadow

medium 7.1.6 Verify Permissions on Backup shadow File Verify, likely false positive

The report shows rw-r----- with group GID 42 (normally shadow), which matches the fix it asks for. Confirm with stat before changing anything.

Rule guidance: To properly set the permissions of /etc/shadow- , run the command: $ sudo chmod 0640 /etc/shadow-

CIS 7.1.6 · file_permissions_backup_etc_shadow

medium 7.1.7 Verify Permissions on gshadow File Verify, likely false positive

The report shows rw-r----- with group GID 42 (normally shadow), which matches the fix it asks for. Confirm with stat before changing anything.

Rule guidance: To properly set the permissions of /etc/gshadow , run the command: $ sudo chmod 0640 /etc/gshadow

CIS 7.1.7 · file_permissions_etc_gshadow

medium 7.1.8 Verify Group Who Owns Backup gshadow File Verify, likely false positive

The report shows rw-r----- with group GID 42 (normally shadow), which matches the fix it asks for. Confirm with stat before changing anything.

Rule guidance: To properly set the group owner of /etc/gshadow- , run the command: $ sudo chgrp shadow /etc/gshadow-

CIS 7.1.8 · file_groupowner_backup_etc_gshadow

medium 7.1.8 Verify Permissions on Backup gshadow File Verify, likely false positive

The report shows rw-r----- with group GID 42 (normally shadow), which matches the fix it asks for. Confirm with stat before changing anything.

Rule guidance: To properly set the permissions of /etc/gshadow- , run the command: $ sudo chmod 0640 /etc/gshadow-

CIS 7.1.8 · file_permissions_backup_etc_gshadow

medium 7.2.10 Ensure All User Initialization Files Have Mode 0740 Or Less Permissive Fix on the host

Rule guidance: Set the mode of the user initialization files to 0740 with the following command: $ sudo chmod 0740 /home/ USER /. INIT_FILE

CIS 7.2.10 · file_permission_user_init_files

low 1.1.2.1.1 Ensure /tmp Located On Separate Partition Decide or record an exception

Needs a disk layout change. Best done in the VM image.

Rule guidance: The /tmp directory is a world-writable directory used for temporary file storage. Ensure it has its own partition or logical volume at installation time, or migrate it using LVM.

CIS 1.1.2.1.1 · partition_for_tmp

low 5.1.14 Set LogLevel to INFO Decide or record an exception

The drop-in sets VERBOSE and this check accepts only INFO. Keep VERBOSE with an exception, or change it.

Rule guidance: The INFO parameter specifices that record login and logout activity will be logged. The default SSH configuration sets the log level to INFO. The appropriate configuration is used if no value is set for LogLevel . To explicitly specify the log level in SSH, add or correct the following line in /etc/ssh/sshd_config.d/00-complianceascode-hardening.conf : LogLevel INFO

CIS 5.1.14 · sshd_set_loglevel_info

unrated 1.5.5 Disable Apport Service Fix on the host

Rule guidance: The Apport modifies certain kernel configuration values at runtime which may decrease the overall security of the system and expose sensitive data. The apport service can be disabled with the following command: $ sudo systemctl mask --now apport.service

CIS 1.5.5 · service_apport_disabled

unrated 2.1.18 Uninstall nginx Package Decide or record an exception

nginx is installed and active. If this host is meant to serve web traffic, record an exception.

Rule guidance: The nginx package can be removed with the following command: $ apt-get remove nginx

CIS 2.1.18 · package_nginx_removed

unrated 2.1.18 Disable nginx Service Decide or record an exception

nginx is installed and active. If this host is meant to serve web traffic, record an exception.

Rule guidance: The nginx service can be disabled with the following command: $ sudo systemctl mask --now nginx.service

CIS 2.1.18 · service_nginx_disabled

unrated 3.3.9 Enable Kernel Parameter to Log Martian Packets on all IPv4 Interfaces Load or persist kernel settings

60-cis-network.conf has the right value but the live value differs. Run sysctl --system and rescan.

Rule guidance: To set the runtime status of the net.ipv4.conf.all.log_martians kernel parameter, run the following command: $ sudo sysctl -w net.ipv4.conf.all.log_martians=1 To make sure that the setting is persistent, add the following line to a file in the directory /etc/sysctl.d : net.ipv4.conf.all.log_martians = 1

CIS 3.3.9 · sysctl_net_ipv4_conf_all_log_martians

unrated 3.3.9 Enable Kernel Parameter to Log Martian Packets on all IPv4 Interfaces by Default Load or persist kernel settings

60-cis-network.conf has the right value but the live value differs. Run sysctl --system and rescan.

Rule guidance: To set the runtime status of the net.ipv4.conf.default.log_martians kernel parameter, run the following command: $ sudo sysctl -w net.ipv4.conf.default.log_martians=1 To make sure that the setting is persistent, add the following line to a file in the directory /etc/sysctl.d : net.ipv4.conf.default.log_martians = 1

CIS 3.3.9 · sysctl_net_ipv4_conf_default_log_martians

## Not checked: review by hand

- 4.3.5 · Ensure Base Chains Exist for Nftables
- 4.3.6 · Set nftables Configuration for Loopback Traffic
- 4.3.4 · Ensure a Table Exists for Nftables
- 4.2.3 · Verify ufw Active
- 4.2.7 · Ensure ufw Default Deny Firewall Policy
- 4.2.4 · Set UFW Loopback Traffic
- 4.2.6 · Ensure ufw Firewall Rules Exist for All Open Ports
- 7.1.11 · Ensure No World-Writable Files Exist
- 7.1.12 · Ensure All Files Are Owned by a Group
- 7.1.12 · Ensure All Files Are Owned by a User