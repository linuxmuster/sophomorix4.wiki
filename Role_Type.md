# sophomorixRole and sophomorixType

## sophomorixType
* every group created by `sophomorix` has an AD attribute `sophomorixType`.

Groups:

| sophomorixType     | created for sophomorixRole/Type     | Description                    | Example                            |
|--------------------|-------------------------------------|--------------------------------|------------------------------------|
| adminclass         | Role: student                       | class of students              | `<s-><any-class-name>`               |
| teacherclass       | Role: teacher                       | group of teachers              | `<s->teachers`                       |
| project            | ---                                 | teacher-picked members         | `p_<any-name>`                       |
| sophomorix-group   | ---                                 | admin-picked members           | `<any name>`                         | 
| room               | Role: computer                      | ??                             | ??
| admins             | Role:schooladministrator            | power over one school          | `<s->admins`                         | 
| school             | Role: all user roles                | one group for each school      | <s>                                |
| powergroup         | teacher,student,globaladministrator | power over all schools         | global-admins,global-teachers, ... |
| alladmins          | Type: admins                        | hirachical members             | all-admins                         |
| allinternetaccess  | Type: internetaccess                | hirachical members             | all-internet                       |
| allwifiaccess      | Type: wifiaccess                    | hirachical members             | all-wifi                           |
| allwebfilter       | Type: webfilter                     | hirachical members             | all-webfilter                      |
| allintranetaccess  | Type: intranetaccess                | hirachical members             | all-intranetaccess                 |
| allprinting        | Type: printing                      | hirachical members             | all-printing                       |
| ouclass            | Type: adminclass                    | students of a school           | `<s->students`                       |
| allclass           |                                     |                                | all-students, all-teachers         |
| allschool          |                                     | all users of all schools       | "SCHOOLS"                          |

`<s>`: schoolname


Managementgroups:

They are special groups. As members they have only users (not other
groups). They change dynamically to allow/disallow the members certain
actions defined by usermembership.


| sophomorixType     | Description                         |
|--------------------|-------------------------------------|
| internetaccess     | members have internetaccess         |
| wifiaccess         | members can use wifi infrastructure |
| webfilter          | members use webfilter               |
| intranetaccess     | members have intranetaccess         |
| printing           | members can print                   |
| alladmins          |                                     |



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