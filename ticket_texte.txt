=========================================================
TICKET-TEXTE FÜR ZAMMAD API (SABOTAGE-SKRIPTE)

### Szenario 01: Webserver (Nginx)

**Ausfall (CRITICAL)**

* **Betreff:** `CRITICAL: Webserver Ausfall auf VM {{ inventory_hostname }}`
* **Text:**
> System: {{ inventory_hostname }}
> Vorfall: Interner Webserver (Nginx) reagiert nicht
> Bitte analysieren Sie den Dienststatus und starten Sie den Webserver!



**Heilung (RESOLVED)**

* **Betreff:** `RESOLVED: Webserver auf VM {{ inventory_hostname }} wieder aktiv`
* **Text:**
> System: {{ inventory_hostname }}
> Status: Behoben (OK)
> Der interne Webserver (Nginx) wurde erfolgreich neu gestartet und Port 80 antwortet wieder mit HTTP 200.



---

### Szenario 02: Login gesperrt

**Ausfall (CRITICAL)**

* **Betreff:** `CRITICAL: Benutzer-Login auf VM {{ inventory_hostname }} gesperrt`
* **Text:**
> System: {{ inventory_hostname }}
> Vorfall: Benutzer 'user' kann sich nicht mehr mit Passwort anmelden.
> Bitte prüfen Sie den Kontostatus (passwd -S user) und entsperren Sie das Konto!



**Heilung (RESOLVED)**

* **Betreff:** `RESOLVED: Benutzer-Login auf VM {{ inventory_hostname }} wieder frei`
* **Text:**
> System: {{ inventory_hostname }}
> Status: Behoben (OK)
> Das Benutzerkonto 'user' wurde wieder entsperrt.



---

### Szenario 03: DNS-Ausfall

**Ausfall (CRITICAL)**

* **Betreff:** `CRITICAL: DNS-Auflösung auf VM {{ inventory_hostname }} ausgefallen`
* **Text:**
> System: {{ inventory_hostname }}
> Vorfall: Domainnamen können nicht mehr aufgelöst werden.
> Bitte prüfen Sie /etc/resolv.conf und stellen Sie den Nameserver wieder her!



**Heilung (RESOLVED)**

* **Betreff:** `RESOLVED: DNS-Auflösung auf VM {{ inventory_hostname }} wieder aktiv`
* **Text:**
> System: {{ inventory_hostname }}
> Status: Behoben (OK)
> Die Datei /etc/resolv.conf wurde aus dem Backup wiederhergestellt.



---

### Szenario 04: fstab Emergency Mode

**Ausfall (CRITICAL)**

* **Betreff:** `CRITICAL: Fehlerhafter fstab-Eintrag auf VM {{ inventory_hostname }}`
* **Text:**
> System: {{ inventory_hostname }}
> Vorfall: /etc/fstab enthält einen ungültigen Datenträger-Eintrag (mount -a schlägt fehl).
> Bitte prüfen Sie /etc/fstab vor dem nächsten Neustart!



**Heilung (RESOLVED)**

* **Betreff:** `RESOLVED: fstab auf VM {{ inventory_hostname }} bereinigt`
* **Text:**
> System: {{ inventory_hostname }}
> Status: Behoben (OK)
> Der fehlerhafte Eintrag in /etc/fstab wurde entfernt.



---

### Szenario 05: SSH-Konfiguration

**Ausfall (CRITICAL)**

* **Betreff:** `CRITICAL: SSH-Konfigurationsfehler auf VM {{ inventory_hostname }}`
* **Text:**
> System: {{ inventory_hostname }}
> Vorfall: Die SSH-Server-Konfiguration enthält einen Syntaxfehler (sshd -t schlägt fehl).
> Bitte prüfen Sie /etc/ssh/sshd_config.d/ und beheben Sie den Fehler!



**Heilung (RESOLVED)**

* **Betreff:** `RESOLVED: SSH-Konfiguration auf VM {{ inventory_hostname }} wieder gültig`
* **Text:**
> System: {{ inventory_hostname }}
> Status: Behoben (OK)
> Die fehlerhafte SSH-Konfigurationsdatei wurde entfernt und sshd -t ist erfolgreich.



---

### Szenario 08: NTP / Systemzeit

**Ausfall (CRITICAL)**

* **Betreff:** `CRITICAL: Systemzeit auf VM {{ inventory_hostname }} verstellt`
* **Text:**
> System: {{ inventory_hostname }}
> Vorfall: NTP-Zeitsynchronisation deaktiviert und Systemdatum auf 2020-01-01 zurückgesetzt.
> Bitte prüfen Sie timedatectl und aktivieren Sie NTP wieder!



**Heilung (RESOLVED)**

* **Betreff:** `RESOLVED: Systemzeit auf VM {{ inventory_hostname }} synchronisiert`
* **Text:**
> System: {{ inventory_hostname }}
> Status: Behoben (OK)
> NTP wurde wieder aktiviert und die Systemzeit synchronisiert sich automatisch.



---

### Szenario 09: Hosts-Manipulation

**Ausfall (CRITICAL)**

* **Betreff:** `CRITICAL: Manipulation in /etc/hosts auf VM {{ inventory_hostname }}`
* **Text:**
> System: {{ inventory_hostname }}
> Vorfall: Aufrufe an google.com werden lokal auf 127.0.0.1 umgeleitet.
> Bitte prüfen Sie /etc/hosts und entfernen Sie den falschen Eintrag!



**Heilung (RESOLVED)**

* **Betreff:** `RESOLVED: /etc/hosts auf VM {{ inventory_hostname }} bereinigt`
* **Text:**
> System: {{ inventory_hostname }}
> Status: Behoben (OK)
> Der manipulierte Eintrag in /etc/hosts wurde entfernt.



---

### Szenario 10: Sudo-Rechte

**Ausfall (CRITICAL)**

* **Betreff:** `CRITICAL: Sudo-Rechte für Benutzer 'azubi' auf VM {{ inventory_hostname }} entzogen`
* **Text:**
> System: {{ inventory_hostname }}
> Vorfall: Benutzer 'azubi' kann keine administrativen Befehle mit sudo mehr ausführen.
> Bitte prüfen Sie die Gruppenmitgliedschaft (groups azubi) und stellen Sie die sudo-Rechte wieder her!



**Heilung (RESOLVED)**

* **Betreff:** `RESOLVED: Sudo-Rechte für 'azubi' auf VM {{ inventory_hostname }} wiederhergestellt`
* **Text:**
> System: {{ inventory_hostname }}
> Status: Behoben (OK)
> Der Benutzer 'azubi' wurde wieder in die Gruppe sudo aufgenommen.



---

### Szenario 11: Bashrc-Fehler

**Ausfall (CRITICAL)**

* **Betreff:** `CRITICAL: Terminal-Fehler (.bashrc) auf VM {{ inventory_hostname }}`
* **Text:**
> System: {{ inventory_hostname }}
> Vorfall: Beim Öffnen des Terminals von 'user' erscheinen Fehlermeldungen und Befehle funktionieren nicht korrekt.
> Bitte prüfen Sie /home/user/.bashrc!



**Heilung (RESOLVED)**

* **Betreff:** `RESOLVED: .bashrc auf VM {{ inventory_hostname }} wiederhergestellt`
* **Text:**
> System: {{ inventory_hostname }}
> Status: Behoben (OK)
> Der fehlerhafte Block wurde aus /home/user/.bashrc entfernt.
