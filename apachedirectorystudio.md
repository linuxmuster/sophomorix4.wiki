# apachedirectorystudio

## Neue Verbindung anlegen


Im Bereich Verbindungen: Rechte Maustaste Neue Verbindung

Erstes Fenster: Netzwerk-Parameter

1. Verbindungsname eingeben: linuxmuster
1. DNS-Name des Servers angeben (bzw. localhost bei ssh-tunnel und  port forwarding)
1. SSL Verschlüsselung (`ldaps://`) benutzen
1. Entscheiden, ob man nur Lesezugriff möchte (empfohlen)
1. Netzwerkparameter überprüfen: Die Verbindung wurde erfolgreich aufgebaut

Zweites Fenster: Authentifizierung
1. Einfache Authentifizierung (simple Bind)
1. User: `cn=Administrator,cn=Users,dc=<example>,dc=<com>`
1. Passwort aus /etc/linuxmuster/.secret/administrator
1. Authentifizierung prüfen (evtl. Zertifikat annehmen)





