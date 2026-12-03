## 2026-11-10: Lab build and first scan

Built an isolated Kali and Metasploitable lab on an internal network and scanned the target with nmap.

nmap -sV -oN ~/nmap_metasploitable.txt 192.168.56.101

## 2026-11-30: Suricata detection

Installed Suricata on the UbuntuServer monitoring VM, watching the lab network adapter (enp0s8) with promiscuous mode on, and loaded the Emerging Threats Open rules.

Problem: Scans from Kali only triggered generic protocol alerts, not named scan alerts.

Cause: Kali (192.168.56.10) is inside HOME_NET (192.168.56.0/24), so rules that expect an outside attacker did not fire.

Fix: Set EXTERNAL_NET to "any" in suricata.yaml, restarted Suricata, and reran the nmap scan.

Result: ET SCAN alerts for the Nmap Scripting Engine, MySQL probes, and SSH probes, all from 192.168.56.10 to 192.168.56.101. Evidence: 04_suricata_et_scan_alerts.png.

Lesson: In a lab where the attacker and targets share one subnet, detection rules need adjusting. On a real network EXTERNAL_NET would stay at its default.

## 2026-11-30: Shipping Suricata alerts into Elastic

Installed Elasticsearch and Kibana (9.x) on the UbuntuServer monitoring VM, capped the Elasticsearch heap at 1 GB, and enrolled Kibana. Installed Filebeat and enabled its Suricata module to read Suricata's eve.json and send events to Elasticsearch. Ran filebeat setup to load the index template, parsing pipeline, and dashboards.

Problems and fixes:
- Elasticsearch rejected the generated elastic password. Reset it with elasticsearch-reset-password -i and chose my own.
- Kibana returned a 503 right after enrollment. Elasticsearch was healthy, so restarted Kibana and waiting a few minutes fixed it.
- Filebeat failed to start. The cause was a YAML error (a line that expected a colon) in the module config, which happened when I uncommented lines. Rewrote suricata.yml with only the needed settings and used filebeat test config to confirm it.

Result: Filebeat running, event count above zero in filebeat-*, Suricata alerts visible in the Kibana dashboard. Evidence: 05_kibana_welcome.png, 06_kibana_suricata_dashboard.png.

Lesson: YAML is whitespace sensitive, so one wrong indent or uncommented comment line stops a service. The foreground command filebeat -e showed the real error that systemd hid.

Next: Install Sysmon on Windows Server and ship its logs, then build a Kibana dashboard.

## 2026-12-01: Sysmon on Windows Server

Installed Sysmon (Microsoft Sysinternals) on the Windows Server 2025 target using the SwiftOnSecurity community config, which controls which activity gets logged. Ran it from an elevated PowerShell.

Verification: Confirmed the Sysmon64 service was running, then opened Notepad and ran whoami. Found matching Event ID 1 (Process Create) entries in the Microsoft-Windows-Sysmon/Operational log, showing the command line, parent process, and file hashes. Evidence: 07_sysmon_process_create.png.

Why it matters: Sysmon records process creation, network connections, and file changes that the default Windows logs miss. It will be the main evidence source for the incident response and forensics phases.

Next: Install Winlogbeat on Windows Server and ship these events to Elasticsearch, so Windows and Suricata data appear side by side in Kibana.

## 2026-12-03: Kibana reinstall, resolved

Problem: Kibana failed to start after editing kibana.yml to add server.host and elasticsearch.hosts settings. Status showed "failed (exit code)" with no detail. Running Kibana manually from the wrong directory (my home folder instead of /usr/share/kibana) first threw a misleading EACCES error on /home/labadmin/package.json, which wasted time before I found the real problem.

Root cause: dpkg tracks kibana.yml as a conffile and refuses to overwrite it on reinstall if it detects local changes, even across a full purge (sudo apt-get purge kibana) and reinstall. My edited, broken file kept surviving every "fresh" install, so every attempt to fix it by reinstalling just restored the same bad file.

Fix: Deleted kibana.yml directly (sudo rm -f /etc/kibana/kibana.yml) rather than editing it, then confirmed dpkg --configure kibana would not recreate it (it reported the package as already configured). Pulled a clean copy directly out of the package's own .deb file instead:
- apt-get download kibana
- dpkg-deb -x kibana_*.deb extracted
- copied extracted/etc/kibana/kibana.yml into place
- reset ownership to root:kibana and permissions to 660

Made only the one edit needed (server.host: "0.0.0.0") and left elasticsearch.hosts alone, letting the enrollment process configure that connection itself rather than hand-editing it again.

Result: Kibana working and reachable. Logged in successfully as elastic. Confirmed old Suricata alert data (from before the reinstall) was still intact and visible in the dashboard, so the whole episode only affected Kibana's own config, not Elasticsearch's indexed data.

Lesson: dpkg's conffile protection is the real explanation for why "reinstalling" didn't fix a broken config file, since a purge and reinstall doesn't guarantee a clean file if dpkg thinks you modified it. Also, a frozen terminal inside a VM doesn't necessarily mean the VM itself is frozen. Try a second, independent connection before resetting or restarting anything.
