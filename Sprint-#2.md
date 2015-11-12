# **Sprint #2**

## Kickoff Meeting

### Location/Time
* Lafferre Hall, W2003
* 11/05/15 - 2:30 PM to 4:00 PM 

### Objectives

* Everyone created sprint 2 git branch
* Prototype on production environment
* Be able to login/logout
* Once logged in, display employees for user

### Attendees

* Ben Friedman
* Josh O'Steen
* Emeka Okoye
* Caleb Albertson
* David Casper
* Derek Kedigh
* Josh Reeves

## Sprint #2 Tasks/Targets

### 

### Database

1. Host Database on OpenShift PHPMyAdmin Cartridge (backlog) `Lead: Josh O`
https://github.com/oriyentel/sisrequest/commit/81ebc7a1f210065784e449d4dcae71d154a129b3
https://github.com/oriyentel/sisrequest/commit/3d92780bd1d95047a75a5cd2b48b37d5994e250a
2. Re-Initialize DML `Lead: All`   


### User Interface
1. Home View/Style/Images `Lead: Derek, Josh R, Emeka, Josh O, Ben`
https://github.com/oriyentel/sisrequest/commit/75821f5a23aa0e5c970286924de5937e8f11cd31
2. Review Page  `Lead: Caleb, Josh R`
               
 
### Logic
1. Login Model `Lead: Ben, Josh O` 
https://github.com/oriyentel/sisrequest/commit/8ff898e022fdc5bed624d123bbb6c5e203346ea3
2. Login Controller `Lead: Josh O, Ben`
https://github.com/oriyentel/sisrequest/commit/8ff898e022fdc5bed624d123bbb6c5e203346ea3
3. Logout Controller `Lead: Ben`
https://github.com/oriyentel/sisrequest/commit/8ff898e022fdc5bed624d123bbb6c5e203346ea3
4. Landing Page Model, Controller `Lead: Emeka, Josh O`
https://github.com/oriyentel/sisrequest/commit/a8305695ed2ba7a3968aaa33771b9dbcd26b06f0

### General
1. Security `Lead: David, Ben`
https://github.com/oriyentel/sisrequest/commit/a61b15a18590bc3836174c5c145602280d8a08a2
2. Wiki `Lead: Josh R, Ben, Emeka, Josh O`    
https://github.com/oriyentel/sisrequest/wiki/Sprint-%232
3. Deployment `Lead: Ben`        
http://bdfd63vm.cloudapp.net/sisrequestDeploy/          
  Login with username: admin | password: admin

###Testing 
1. SQL Injection in the password field of the login form. Attempt to input " 1234' or '1=1 " (without double quotes, with single quotes)



------------------------------------------------------------------------------------------------------------------


Summary:  Our first objective during this sprint was to actually have our application properly hosted on OpenShift. After hours of attempting to successfully configure the application to run on OpenShift, we decided to change our hosting environment to Ben's Azure cloud in order to be able to move forward with development. After tasks were delegated for this sprint, we were able to successfully setup the deployment environment database, update and test our login module, and upload our landing page module. We researched CodeIgniter methods to prevent XSS and SQL injection attempts, and found that instead of prepared statements we need to use query binding. Unfortunately, we were unable to successfully implement this solution for Sprint 2 and will make this task a priority for one team member in Sprint 3. Our primary goal objective for Sprint 2 was to not only have our prototype hosted but to actually be able to log in and display data related to that user.