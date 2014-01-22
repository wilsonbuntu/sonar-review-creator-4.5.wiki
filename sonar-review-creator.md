 Home made tool, based on [SonarQube Web Services *3.5.1*](http://docs.codehaus.org/display/SONAR/Web+Services) that browse Sonar violations of a project for a period of time and create an assigned Review for each violation.  
It works with *Git* and *Svn* projects whatever the language as soon as the Sonar analysis can run (so far, tested with *Php*, *Java*, and *Python*)

## Context
At work, despite of the good resolutions we took, the large amount of code written each day generates code violations that get drowned and forgotten. 
To avoid violations miss, the manual assignment of violations was tried for some time. Unfortunately, it sometimes creates bad feelings for the receiver.

## Goal
   * Automate Review creation for each violation so that we do not loose track of violations.
   * Get a fast notice of the created violations without having to browse the violations on the Sonar web interface.

## How it works
![Create Reviews Flow](https://raw2.github.com/tomslabs/sonar-review-creator/blob/master/wikiImages/createReviewsFlow.png)

## Example on How to use sonar-review-creator

### Create a git repo that will host your private company settings
Lets call it bomSonarReviewCreator.git for the next steps.  
   1- Add it sonar-review-creator.git as a git submodule :  
`git submodule add git://github.com/tomslabs/sonar-review-creator.git`  
  

   2- Create file runBomSonarReviewCreator.sh  
`#!/bin/bash`

`PROJECT=$1`
`NB_DAYS=$2`

`git submodule init`  
`git submodule update`  
`git submodule sync`

`cp confs/ldap-aliases.json sonar-review-creator/app/config/`
`cp confs/${PROJECT}.ini sonar-review-creator/app/config/sonar-review-creator.ini`

`sed -i "s/nbDaysBackward = 1/nbDaysBackward = $NB_DAYS/g" sonar-review-creator/app/config/sonar-review-creator.ini`

`cd sonar-review-creator`  
`php ./runSonarReviewCreator.php  `

   3- Copy one of the confs ini file and rename it after the name of your project  
      * mind the path of the job that runs the Sonar analysis for your project (path on the Jenkins slave machine)  
      * mind the project name that is its name in Sonar. Is is its maven artifactId if I'm right (ex: com.bom.too:project-name)  
  

   4- Commit and `git push origin master`

### Jenkins : Declare and configure your project
   * Project job conf to trigger BomSonarReviewCreator :
      * PROJECT var value must exactly match the name of the bomSonarReviewCreator ini file <br />
        ![Jenkins job conf for the jobs who triggers BomSonarReviewCreator](https://github.com/tomslabs/sonar-review-creator/blob/master/wikiImages/TriggerToBomSonarReviewCreator.png)

   * Update job BomSonarReviewCreator to add project :
      PROJECT var value must exactly match the name of the bomSonarReviewCreator ini file <br />
      ![Jenkins job conf for BomSonarReviewCreator](https://github.com/tomslabs/sonar-review-creator/blob/master/wikiImages/AddProjectToBomSonarReviewCreator.png)

   * Sonar myProfile : enable reviews notifications : <br />
      ![Sonar : myProfile, enable reviews notifications](https://github.com/tomslabs/sonar-review-creator/blob/master/wikiImages/myProfileEnableReviewsNotifications.png)
