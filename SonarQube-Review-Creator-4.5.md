 Home made tool, based on [SonarQube Web Services *4.5.1*](http://docs.sonarqube.org/display/DEV/Web+Service+API) that browse Sonar violations of a project for a period of time and create an assigned Review for each violation.  
It works with *Git* and *Svn* projects whatever the language as soon as the Sonar analysis can run (so far, tested with *Php*, *Java*, and *Python*)

## Context
At work, despite of the good resolutions we took, the large amount of code written each day generates code violations that get drowned and forgotten. 
To avoid violations miss, the manual assignment of violations was tried for some time. Unfortunately, it sometimes creates bad feelings for the receiver.

## Goal
   * Automate Review creation for each violation so that we do not loose track of violations.
   * Get a fast notice of the created violations without having to browse the violations on the Sonar web interface.

## How it works

![Create Reviews Flow](https://raw.githubusercontent.com/wilsonbuntu/sonar-review-creator-4.5/master/wikiImages/createReviewsFlow.png)

## Example on How to use sonar-review-creator

### Create a git repo that will host your private company settings
Lets call it bomSonarReviewCreator.git for the next steps.  
   1- Add it sonar-review-creator-4.5.git as a git submodule :  
`git submodule add git://github.com/wilsonbuntu/sonar-review-creator-4.5.git`  
  

   2- Create file runBomSonarReviewCreator-4.5.sh  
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
        ![Jenkins job conf for the jobs who triggers BomSonarReviewCreator](https://raw.githubusercontent.com/wilsonbuntu/sonar-review-creator-4.5/master/wikiImages/TriggerToBomSonarReviewCreator.png)

   * Update job BomSonarReviewCreator to add project :
      PROJECT var value must exactly match the name of the bomSonarReviewCreator ini file <br />
      ![Jenkins job conf for BomSonarReviewCreator](https://raw.githubusercontent.com/wilsonbuntu/sonar-review-creator-4.5/master/wikiImages/AddProjectToBomSonarReviewCreator.png)

   * Sonar myProfile : enable reviews notifications : <br />
      ![Sonar : myProfile, enable reviews notifications](https://raw.githubusercontent.com/wilsonbuntu/sonar-review-creator-4.5/master/wikiImages/myProfileEnableReviewsNotifications.png)

## Reviews (or how we chose to deal with Reviews in my company)
### How to fix them
* Just fix it, commit and push. As soon as the above flow runs again, the review will automatically get closed.  

### Special cases 
* **That review is not for me**
      * for example when you created a function and someone else adds code that brings the method complexity above the threshold.
      * Re-assign the review *manually* to the right person
* **That review cannot be solved**
      * for example when you're asked to replace a print call by the use of a logger. You don't want to do it because in your case, it is a tool that needs that print call.
      * Click on the _False-positive_ button on the review page
* **I don't understand the review**
      * Click on the Rule link to get an explanation. If it's not enough talk with other developers.
* **I disagree with the review**
      * Discuss it with other developers of other teams and take a decision as to keep the Rule or not.
      * Do not remove a Rule without discussing it !! Other teams metrics would change and trends would change without explanation.
  