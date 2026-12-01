ICT-Support Training Lab - Automatisierung

Dieses Repository enthält die Ansible-Playbooks zur Automatisierung eines Support-Trainingslabors. Über Semaphore können gezielt Fehlerzustände (Sabotage) auf einer Ziel-VM erzeugt und per Knopfdruck wieder behoben (Heilung) werden.

Dies ermöglicht ein realistisches, reproduzierbares Training für den 1st- und 2nd-Level-Support.

🎯 Zielumgebung

Betriebssystem: Linux Mint (Proxmox VM)

IP-Adresse: 10.80.49.125

# Ansible Zammad Scenarios (IT-Support Labor)

Dieses Repository enthält automatisierte **Ausfall- (Sabotage) und Heilungs-Playbooks** für Linux-Test-VMs. Die Szenarien werden über **Semaphore UI** gestartet und versenden automatisch Störungs- (`CRITICAL`) sowie Entwarnungsmeldungen (`RESOLVED`) per E-Mail über **SMTP2GO (SSL Port 443)** an das Ticketsystem (Zammad) bzw. an eine Test-Adresse.

---

## Architektur & Funktionsweise

* **Steuerung:** Semaphore UI zieht dieses Repository automatisch vor jedem Task-Lauf.
* **Mail-Versand:** Erfolgt direkt vom Semaphore-Server (`delegate_to: localhost`, `become: no`) über `community.general.mail` an `mail-eu.smtp2go.com` (Port `443`, `secure: always`). Dadurch werden restriktive Firewall-Regeln für Standard-SMTP-Ports umgangen.
* **Übergabe & Sicherheit:** Es sind **keine Passwörter oder festen Absenderadressen** im Code hinterlegt. Alle Zugangsdaten werden zentral in Semaphore UI verwaltet.

---

## Voraussetzungen in Semaphore UI

In Semaphore UI muss unter **Variable Groups → `SSH-NoCheck`** (Bereich *Extra variables*) Folgendes hinterlegt sein:

| Variable | Beschreibung | Beispielwert |
| :--- | :--- | :--- |
| `smtp2go_user` | SMTP2GO Benutzername | `ansible_playbooks` |
| `smtp2go_pass` | SMTP2GO Passwort | *(geheim)* |
| `smtp2go_sender_email` | Verifizierte Absenderadresse in SMTP2GO | `bujamin.aliu@jsw.swiss` |

> **Hinweis zur Übergabe / Produktivbetrieb:**
> * Soll später eine neutrale Absenderadresse (z. B. `monitoring@jsw.swiss`) genutzt werden, muss diese nur einmalig in SMTP2GO verifiziert und in Semaphore unter `smtp2go_sender_email` angepasst werden.
> * Im Testbetrieb gehen die Mails an `{{ smtp2go_sender_email }}`. Für den Produktivbetrieb mit Zammad wird in den Playbooks das Feld `to:` auf `support@jsw.swiss` gestellt.
> * Sicherstellen, dass `ansible_become_user` nicht auf einen unprivilegierten Benutzer gesetzt ist (Standard: `root`).

---

## Enthaltene Szenarien

Jedes Szenario besteht aus einem **Ausfall-Playbook** (simuliert das Problem + erstellt Ticket) und einem **Heilungs-Playbook** (behebt das Problem + sendet Entwarnung).

| Nr. | Szenario | Ausfall-Playbook | Heilungs-Playbook | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| **01** | Webserver (Nginx) | `01_webserver_ausfall.yml` | `01_webserver_heilung.yml` | Stoppt Nginx & öffnet Terminal / Startet Nginx (inkl. Systemd-Fallback) & prüft Port 80 |
| **02** | Login gesperrt | `02_login_gesperrt.yml` | `02_login_heilung.yml` | Sperrt das Passwort von `user` via `passwd -l` / Entsperrt via `passwd -u` |
| **03** | DNS-Ausfall | `03_dns_sabotage.yml` | `03_dns_heilung.yml` | Sichert `/etc/resolv.conf` & trägt ungültigen Nameserver ein / Stellt Backup wieder her |
| **04** | fstab Fehler | `04_fstab_emergency_mode.yml` | `04_fstab_heilung.yml` | Fügt ungültige UUID in `/etc/fstab` hinzu / Entfernt fehlerhaften Eintrag |
| **05** | SSH-Konfiguration | `05_ssh_sabotage.yml` | `05_ssh_heilung.yml` | Legt fehlerhafte Drop-in-Datei in `/etc/ssh/sshd_config.d/` an / Entfernt Datei & prüft mit `sshd -t` |
| **08** | NTP / Systemzeit | `08_ntp_zeit_verstellt.yml` | `08_ntp_heilung.yml` | Deaktiviert NTP & setzt Datum auf `2020-01-01` / Aktiviert NTP wieder |
| **09** | Hosts-Manipulation | `09_hosts_sabotage.yml` | `09_hosts_heilung.yml` | Leitet `google.com` in `/etc/hosts` auf `127.0.0.1` um / Entfernt Eintrag |
| **10** | Sudo-Rechte | `10_sudo_rechte_entzogen.yml` | `10_sudo_heilung.yml` | Entzieht Demo-Benutzer `azubi` die `sudo`-Gruppe / Fügt `azubi` wieder hinzu |
| **11** | Bashrc-Fehler | `11_bashrc_sabotage.yml` | `11_bashrc_heilung.yml` | Fügt Fehlerblock & `ls`-Alias in `/home/user/.bashrc` ein / Entfernt Block sauber |

---

## Neues Template in Semaphore UI anlegen

1. In Semaphore UI auf **Task Templates → New Template** klicken.
2. **Name** vergeben (z. B. `03 - DNS Sabotage`).
3. **Playbook Filename** exakt wie in der Tabelle oben eintragen (z. B. `03_dns_sabotage.yml`).
4. **Inventory**, **Repository** (`ansible-zammad-scenarios`) und **Environment** (`SSH-NoCheck`) auswählen.
5. Mit **Create** speichern.
