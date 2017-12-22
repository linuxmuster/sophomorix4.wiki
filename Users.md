# Users and their sophomorixRole


## sophomorixRole
* every user/computer created by `sophomorix` has an AD attribute `sophomorixRole`.

Existing Roles:

| sophomorixRole       | Description                                    |   
|----------------------|------------------------------------------------|                                                                       
| teacher              | Teacher with administrative acces to students  |                                                     
| student              | student                                        |                                                                
| examuser             | user in an exam                                |                                                                   
| computer             | The windows account ($account)                 |                                                                        
| globaladministrator  | Administrator, access to all schools           |                                  
| schooladministrator  | Administrator access to one school             |                                    
| globalbinduser       | user for a bind to AD to access all schools    |                              
| schoolbinduser       | user for a bind to AD to access all schools    |                              

Proposed Roles:

| Rolle                | Beschreibung                          |   
|----------------------|---------------------------------------|                                                                       
| guestteacher         | limited teacher ??                    |
| powerstudent         | student with more power ??            |                                                          
| janitor              | student-like, but equal to teachers   |                                                          




# Creating a new Role