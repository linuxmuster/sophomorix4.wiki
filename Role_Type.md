# sophomorixRole and sophomorixType

## sophomorixType
* every group created by `sophomorix` has an AD attribute `sophomorixType`.

## sophomorixRole
* every user/computer created by `sophomorix` has an AD attribute `sophomorixRole`.


| Status| Rolle                | Beschreibung  |   
|-------|----------------------|----------------|                                                                       
| OK    | teacher              | Lehrer mit Zugriff in Schülerhomes |                                                     
| OK    | student              | Schüler, Home Überwachbar  |                                                                
| OK    | examaccount          | Klassenarbeitsaccunt    |                                                                   
| OK    | computer             | $account           |                                                                        
| ??    | guestteacher         | Lehrer mit pädagogischen Funktionen, Schülerdaten nicht einsehbar (für z.B. VHS-Kurse)  |
| ??    | powerstudent         | Schüler, Home nicht überwachbar  |                                                          
| OK    | globaladministrator  | Administrator mit Zugriff auf die Daten ALLER Schulen    |                                  
| OK    | schooladministrator  | Administrator mit Zugriff auf die Daten einer Schule                                    
| OK    | globalbinduser       | User für einen Bind von einem externen Rechner (alle Schulen)  |    |                           
| OK    | schoolbinduser       | User für einen Bind von einem externen Rechner (1 Schule)    |                              




# Creating a new Role