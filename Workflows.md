# Workflow of synchronisation user files


# Workflow of user status

The following user statii exist:

![Worflow](https://github.com/linuxmuster/sophomorix4/blob/xenial/development/user-workflow.png)

## Automatic statii 

are handled by `sophomorix-add`  and `sophomorix-update` (Yellow arrows):

### Creating users:


        Status U: Ein User der in den Konfigurationsdateien steht und mit sophomorix-add angelegt wurde.
        Status S: Ein User der mit sophomorix-check –injectline <Datei>:<Zeile> und sophomorix-add angelegt wurde. Dies ermöglicht z.B. eine Selbstanmeldung eines Users mit der Schulkonsole.

### Missing users in files or given with option `–injectline`:

        Status T: Ein User der in den Dateien bzw. –injectline fehlt wird von sophomorix-check/sophomorix-update auf T gesetzt wurde. Er kann sich weiterhin einloggen.
        Status D: Ein User der in den Dateien bzw. –injectline fehlt wird nach dem konfigurierbaren Tolerations-Zeitraum von sophomorix-check/sophomorix-update auf D gesetzt. Er kann sich ncht mehr einloggen.
        Status R: Ein User der in den Dateien bzw. –injectline fehlt wird nach dem konfigurierbaren Deaktivierungs-Zeitraum von sophomorix-check/sophomorix-update auf R gesetzt. Er kann mit sophomorix-kill gelöscht werden.

### Reemerging users in files or given with option  `–injectline`:

        Status A: Wiederauftauchende user werden von sophomorix-check/sophomorix-update wieder aktiviert.

## Manual statii 

Außerdem können User mit sophomorix-user von Hand in jeden Status versetzt werden. Die üblicherweise notwendigen Status sind mit dunkelcyan-Pfeilen angegeben:

    Freischalten eines Users:
        sophomorix-user -u <user> -E schaltet ein user vorübergehend frei.
        Beispiel: Ein user der lange nicht in den Schuldateien ist, aber am Unterricht teilnimmt (Berufsschule: Betriebswechsel mit verzögerter Wiederanmeldung).
    Sperren eines Users:
        sophomorix-user -u <user> -L sperrt einen User. Der User bleibt trotzdem im automatischen Kreislauf und wird bis zu Löschen weitertransportiert. Jedoch wird er NICHT automatisch wieder aktiviert.
        Beispiel: Strafmaßnahme Computerverbot. Sollte der User vergessen werden, wird er irgedwann trotzdem gelöscht.
    Löschen eines Users:
        sophomorix-user -u <user> -K markiert einen User als löschbar. In diesem löschbaren, deaktivierten Zustand bleibt der user. Er wird von sophomorix-check/sophomorix-update nicht wieder automatisch aktiviert.
        Beispiel: Lehrer der mit falschen Loginnamen angegt wurde.
    Einfrieren eines Users:
        sophomorix-user -u <user> -F friert einen Useraccount ein. In diesem deaktivierten Zustand bleibt der dauerhaft.
        Beispiel: Lehrer im Auslandsschuldienst der wahrscheinlich wieder kommt, aber keinen Zugang braucht.
    Erhalten eines Users:
        sophomorix-user -u <user> -P sorgt dafür dass ein Useraccount benützbar erhalten bleibt.
        Beispiel: Schüler der die Hompage der Schule betreut und seinen Account auch nach ausscheiden aus der Schule weiter benützen können soll.
