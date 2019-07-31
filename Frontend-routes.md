# Frontend Routes

Our components are organized as follows: 
* `Root`
  * `App`
    * `NavBar`
    * Main Component
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
   * `Splash`

* `/login`
   * `SessionForm`

* `/signup`
   * `SessionForm`

* `/feed`
   * `PostForm`
   * `PostIndex`
      * `PostIndexItem`
   * `UserComponent`        //will be on the side      

* `/loop/userId`            //will be changing the name of the app 
   * `ExperienceIndex`
      * `ExperienceIndexItems`
   * `EducationIndex`
      * `EducationIndexItems`
   * `SkillIndex`
      * `SkillIndexItems`
   * `InterestComponent`


* `/connection`
   * `ConnectionIndex`  //index page for all people currentUser is following (shows their mini profiles)