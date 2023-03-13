# Überblick Bnutzermanagement einer (oder mehrerer) Schulen mit linuxmuster.net

Der abgebildete Workfow beinhaltet den Workflow eines linuxmuster.net Servers, wie  hier dargestellt: https://github.com/linuxmuster/sophomorix4/wiki/Workflows

![Overview User Management](https://github.com/linuxmuster/sophomorix4/blob/bionic/development/workflow_complete.png)

## Befüllen des AD

1. Aus dem Schulverwaltungsprogramm werden die aktiven SchülerInnen mit Namen, Geburtstdatum, Klasse exportiert.
2. Mit sophomorix-Behehlen (Konsole oder über die Webui) werden diese <schule.>students.csv importiert/synchronisiert
3. Zusätzliche Dateien <schule.>teacher.csv  bzw. <schule.>extrastudents.csv (für Sekretariat, Hausmeister, ...) ergänzen Benutzer

## Nutzen des AD innerhalb linuxmuster.net

Innerhalb der Schule nutzen bei linuxmuster.net folgende Dienste das AD via LDAP:
  * Samba Fileserver (Zugriffe auf Home-Verzeichnis, Tausch-Verzeichnisse, ...)
  * OPNSense Firewall (Administrationsgruppen <schule->internet, <schule->wifi)
  * Optional Print Server (Administrationsgruppen <schule->printing, <schule>)
  * Optional LDAP-Browser z.B. https://github.com/linuxmuster/sophomorix4/wiki/apachedirectorystudio