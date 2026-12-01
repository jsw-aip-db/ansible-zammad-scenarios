Mit dieser Anleitung kannst du das komplette IT-Support-Labor (Ziel-VM, GitHub, SMTP2GO und Semaphore UI) jederzeit von Grund auf selbst neu aufbauen oder an jemanden übergeben.

1. **Ziel-VM vorbereiten:** Prerequisite.
Richte eine Linux-VM (z. B. Debian oder Ubuntu) im Netzwerk ein, installiere den OpenSSH-Server sowie Nginx (für Szenario 01) und stelle sicher, dass der Benutzer für Ansible volle `sudo`-Rechte besitzt.
*Verifizierung:* Du kannst dich vom Semaphore-Server per SSH auf der Ziel-VM anmelden und administrative Befehle als `root` ausführen.


2. **GitHub-Repository anlegen:** 5 min.
Erstelle ein neues GitHub-Repository (z. B. `ansible-zammad-scenarios`) und lade alle Sabotage- und Heilungs-Playbooks (`.yml`-Dateien) sowie deine `README.md` hoch.
*Verifizierung:* Alle Playbooks liegen auf dem `main`-Branch und enthalten keine hartcodierten Passwörter oder festen Absenderadressen.


3. **Absender in SMTP2GO verifizieren:** 5 min.
Lege in SMTP2GO einen SMTP-Benutzer an und schalte unter **Sending → Verified Senders** die gewünschte Absenderadresse (z. B. deine persönliche Test-Adresse oder später `monitoring@jsw.swiss`) frei. Bestätige den Verifizierungslink im Postfach.
*Verifizierung:* Die Adresse erscheint in SMTP2GO mit dem Status **Verified**.


4. **Grundkonfiguration in Semaphore UI anlegen:** 10 min.
Öffne dein Projekt in Semaphore UI und richte nacheinander diese drei Bereiche ein:

1. **Key Store:** SSH-Zugang (Key oder Passwort) für die Ziel-VM hinterlegen.
2. **Inventory:** Statisches Inventory mit der IP-Adresse der Ziel-VM (z. B. `10.80.49.125`) anlegen und mit dem Key verknüpfen.
3. **Repositories:** Deine GitHub-Repository-URL (`main`-Branch) eintragen.
*Verifizierung:* Alle drei Einträge sind ohne Fehlermeldung gespeichert.


5. **Variable Group konfigurieren:** 5 min.
Erstelle unter **Variable Groups** eine Gruppe (z. B. `SSH-NoCheck`) und hinterlege unter **Extra variables** die Werte für `smtp2go_user`, `smtp2go_pass` und `smtp2go_sender_email`. Achte darauf, dass `ansible_become_user` nicht auf einen normalen Benutzer gesetzt ist, sondern `root` bleibt. Falls du später die Zammad-API nutzt, kommen hier zusätzlich `zammad_url`, `zammad_api_token` und `zammad_group` rein.
*Verifizierung:* Alle Variablen sind gespeichert und in der Übersicht der Variable Group sichtbar.


6. **Task Templates erstellen:** 10 min.
Lege unter **Task Templates → New Template** für jedes Playbook einen eigenen Eintrag an. Vergib einen klaren Namen (z. B. `01 - Webserver Ausfall`), trage den exakten Dateinamen aus GitHub ein (z. B. `01_webserver_ausfall.yml`) und wähle dein Inventory, Repository sowie die Variable Group `SSH-NoCheck` aus.
*Verifizierung:* Alle Ausfall- und Heilungs-Templates erscheinen sauber sortiert in der Template-Übersicht.


7. **Testlauf durchführen:** 5 min.
Starte zuerst das Template `01 - Webserver Ausfall` und prüfe, ob der Task grün durchläuft (`failed=0`) und die `CRITICAL`-Mail in deinem Postfach landet. Starte direkt danach `01 - Webserver Heilung` als Gegenprobe.
*Verifizierung:* Beide Durchläufe enden ohne Fehler, Nginx antwortet wieder auf Port 80 und die `RESOLVED`-Mail ist angekommen.


8. **Auf Produktivbetrieb umstellen:** Optional.
Sobald alle Szenarien sauber getestet sind, ändere in den Playbooks das Empfängerfeld `to:` von deiner Test-Variable auf die echte Ticketsystem-Adresse (`support@jsw.swiss`) – oder wechsle auf die Zammad-API-Vorlage – und committe die Änderung auf GitHub.
*Verifizierung:* Beim nächsten Testlauf wird automatisch ein neues Ticket direkt in Zammad eröffnet.
