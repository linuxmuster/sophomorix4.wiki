# Groups and their sophomorixType

## The different sophomorix-groups explained




## sophomorixType
* every group created by `sophomorix` has an AD attribute `sophomorixType`.
* The attribute `sophomorixType` is automatically assigned to the groups by sophomorix

Overview of Group-Types created by sophomorix:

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

