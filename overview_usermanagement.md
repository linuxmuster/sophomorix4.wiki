# Überblick Bnutzermanagement einer (oder mehrerer) Schulen mit linuxmuster.net

Der abgebildete Workfow beinhaltet den Workflow eines linuxmuster.net Servers, wie  hier dargestellt: https://github.com/linuxmuster/sophomorix4/wiki/Workflows

![Overview User Management](https://github.com/linuxmuster/sophomorix4/blob/bionic/development/workflow_complete.png)

## Befüllen des AD

1. Aus dem Schulverwaltungsprogramm werden die aktiven SchülerInnen mit Namen, Geburtstdatum, Klasse exportiert.
2. Mit sophomorix-Behehlen (Konsole oder über die Webui) werden diese <schule.>students.csv importiert/synchronisiert
3. Zusätzliche Dateien <schule.>teacher.csv  bzw. <schule.>extrastudents.csv (für Sekretariat, Hausmeister, ...) ergänzen Benutzer

## Nutzen des AD innerhalb einer linuxmuster.net-Schule

Innerhalb der Schule nutzen bei linuxmuster.net folgende Dienste das AD via LDAP:
  * Samba Fileserver (Zugriffe auf Home-Verzeichnis, Tausch-Verzeichnisse, ...)
  * OPNSense Firewall (Administrationsgruppen <schule->internet, <schule->wifi)
  * Optional Print Server (Administrationsgruppen <schule->printing, <schule>)
  * Optional LDAP-Browser z.B. https://github.com/linuxmuster/sophomorix4/wiki/apachedirectorystudio

## Nutzen des AD via LDAP außerhalb einer linuxmuster.net-Schule
### Voraussetzungen
  * Der zugreifende Server ist vertrauenswürdig
  * Es ist ein spezieller Zugriffs-Benutzer angelegt https://github.com/linuxmuster/sophomorix4/wiki/bindusers  
  * Port für LDAP ist in der Firewall offen (Zugriff von außen)

### Beispiele
  * Nextcloud-Server
    * Benutzer aus dem AD via LDAP holen
    * Gruppen:
      * Möglichkeit A: Gruppen aus dem AD holen
      * Möglichkeit B: Nextcloud Circles nutzen (Eigene Gruppen in Nextcloud: personal, public, closed, secret)
      * Möglichkeit C: Mischen von A und B nicht empfohlen
  * Dokuwiki/OpenSchulportfolio
      * Benutzer aus AD via LDAP holen
      * Gruppe der Administratoren auf dem Dokuwikiserver erstellen
  * Moodle-Lernplattform
      * Benutzer holen, E-Mail ergänzen durch Schüler (Bestätigung erforderlich)
      * Kurse (Gruppen) per Einladung, oder Zusammenklicken