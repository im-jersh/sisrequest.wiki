# **Sprint #3**

## Kickoff Meeting

### Location/Time
* Lafferre Hall, W2003
* 11/12/15 - 3:00 PM to 4:30 PM 

### Objectives

* Finish seeding all database tables
* Refactor html/css
* Be able to submit requests
* SIS login should pull all departments and their corresponding employees

### Attendees

* Ben Friedman
* Josh O'Steen
* Emeka Okoye
* Caleb Albertson
* David Casper
* Derek Kedigh
* Josh Reeves

## Sprint #3 Tasks/Targets

### Database
1. Seed file `Lead: Emeka, Josh O`  
https://github.com/oriyentel/sisrequest/commit/9f8e33ddcc8034ebdac352884747c63ea09a3563
2. Request type tables for requests 100-149 seeded `Lead: David`
https://github.com/oriyentel/sisrequest/commit/c8b6c8875c3753809dbbefbe56884a7169f296c0

### User Interface
1. Style navigation bar & data list `Lead: Josh O, Derek K`
https://github.com/oriyentel/sisrequest/commit/1ded38f8df88013718a2501e9b54c5b83d817140 
https://github.com/oriyentel/sisrequest/commit/5dc256e06384a41245e01f14e67d49ec64e7a048
https://github.com/oriyentel/sisrequest/commit/4dd7675842a66337e84380a7f5f68db2b6bbbf12

2. Style employee info section `Lead: Josh O, Josh  R`
https://github.com/oriyentel/sisrequest/commit/d4d7af696946af48cf1e019da65d711c6a6c31dc 
https://github.com/oriyentel/sisrequest/commit/47bbae36f5ff99768aa3d60eeac17359272dcfac             
 
### Logic
1. Admin landing page - Pull all employees with their records `Lead: Josh O`
https://github.com/oriyentel/sisrequest/commit/1ded38f8df88013718a2501e9b54c5b83d817140
2. SISAdmin/Admin Landing page - Pull all departments, additional implementation `Lead: Emeka`
https://github.com/oriyentel/sisrequest/commit/9f8e33ddcc8034ebdac352884747c63ea09a3563
https://github.com/oriyentel/sisrequest/commit/f52f6c0a068850985c1e4fd6fbb0af213a3be97d
3. Live search functionality `Lead: Ben`
https://github.com/oriyentel/sisrequest/commit/8daf00bd1a3c7b4f0fcd6febe39f1c17b4cdfb5b
https://github.com/oriyentel/sisrequest/commit/3e6351ef6bd75e7d95a26942759a96e8f08393a5
4. Selecting employee fills employee detail section `Lead: Josh O` 
https://github.com/oriyentel/sisrequest/commit/4779bf92bb40e61db83a3256bf5a45c754e24368

### Deployment
1. Fix OpenShift deployment configuration `Lead: Josh O`
https://github.com/oriyentel/sisrequest/commit/df4a40bbbe47f9ef775569605787629f87dd1688

### General
1. Change layout & UI elements `Lead: Derek, Josh R`

2. Wiki `Ben Friedman, Josh O'Steen, Emeka Okoye, David Casper, Derek Kedigh, Josh Reeves`

###Testing 
1. Password field of Login form tested for SQL injection attacks using "1234' or '1=1" as the test condition.
Login test failed initially, login was successful with above string. `Lead: David`
https://github.com/oriyental/sisrequest/commit/ea9a05e43fb08355a51114a74ea3cb3d805481b7
2. XSS Cleaning enabled `Lead: David`
https://github.com/oriyentel/sisrequest/commit/7b25bf104a5f103fae210dd934dbe3de8af8c7f5


---------------------------------------------------------------------------------------------------------


Summary: This sprint mostly involved retrieving data from the database in order to populate the employees data list and information detail section. We also fixed our [OpenShift](https://sisrequest-oriyentel.rhcloud.com) configuration so our deployment is now at there instead of an Azure account. We also completed a lot of the styling to conform to our original mockup. 