1. Variablen in Semaphore UI hinterlegenErgänze in Semaphore unter Variable Groups → SSH-NoCheck → Extra variables:VariableBeschreibungBeispielwertzammad_urlBasis-URL eures Zammad-Servers (ohne / am Ende)[https://zammad.jsw.swiss](https://zammad.jsw.swiss)zammad_api_tokenPersonal Access Token aus Zammad (Profil → Token Access → Recht ticket.agent)(geheim)zammad_groupZiel-Gruppe in ZammadUsers (oder z. B. IT-Support)

---
- name: Vorlage - Zammad Ticket direkt via REST-API erstellen
  hosts: all
  become: yes
  become_user: root
  tasks:
    - name: Erstelle Zammad-Ticket via REST-API
      ansible.builtin.uri:
        url: "{{ zammad_url }}/api/v1/tickets"
        method: POST
        headers:
          Authorization: "Token token={{ zammad_api_token }}"
          Content-Type: "application/json"
        body_format: json
        body:
          title: "CRITICAL: Störung auf VM {{ inventory_hostname }}"
          group: "{{ zammad_group }}"
          customer: "{{ smtp2go_sender_email }}"
          article:
            subject: "CRITICAL: Störung auf VM {{ inventory_hostname }}"
            body: |
              System: {{ inventory_hostname }}
              Vorfall: Beschreibung der Störung hier eintragen.

              Bitte analysieren und beheben Sie das Problem!
            type: "note"
            internal: false
        status_code: 201
      delegate_to: localhost
      become: no

    # --- Hier folgt der eigentliche Sabotage- oder Heilungs-Task ---
    - name: Beispiel-Task auf der Ziel-VM
      ansible.builtin.debug:
        msg: "Hier kommt dein eigentlicher Task für {{ inventory_hostname }} hin."

Kurze Hinweise zur Anpassung
group: Muss exakt so heißen wie eine existierende Gruppe in eurem Zammad (Groß-/Kleinschreibung beachten).

customer: Zammad ordnet das Ticket automatisch dem Benutzer mit dieser E-Mail-Adresse zu (aktuell wieder über deine Variable smtp2go_sender_email).

status_code: 201: Zammad antwortet bei erfolgreicher Ticket-Erstellung mit 201 Created. Sollte ein selbstsigniertes SSL-Zertifikat auf dem Zammad-Server laufen, ergänze unter status_code: 201 noch die Zeile validate_certs: no.
