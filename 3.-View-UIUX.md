# UI/UX

![](https://github.com/hagglunr/EECS441-WolverineWildForce/blob/main/assets/flowchart.PNG)

### [Figma Diagram](https://www.figma.com/file/9R9wuQkWko9A0rnC27fL6T/UI%2FUX-Design-Final?node-id=0%3A1)
* Start: 
  * App does not require the user to use an account
  * App logo on top of the screen
  * Empty text boxes indicate to the user that they should click them
  * **Justification:** in usability tests, all users were able to identify where to start the search with empty text boxes with this design. Both mockup designs had a similar start screen

* [Search Screens:](https://github.com/hagglunr/EECS441-WolverineWildForce/blob/main/MapDisplay/app/src/main/java/edu/umich/mwassink/mapdisplay/MainActivity.kt)
  * Search for both building and room then look for results
  * Upon entering the fields, the user can hit search
  * **Justification:** in usability tests, all users were able to identify how to finish searching by entering both the room and the building as a string; however, since this activity is very similar to our final activity, we believe this is an acceptable change and the results would not differ
<img src="https://github.com/hagglunr/EECS441-WolverineWildForce/blob/main/assets/mvp_search_pier.png" width="200" height="440" />
<img src="https://github.com/hagglunr/EECS441-WolverineWildForce/blob/main/assets/mvp_search_searching_building.png" width="200" height="440" />
<img src="https://github.com/hagglunr/EECS441-WolverineWildForce/blob/main/assets/mvp_search_bbb.png" width="200" height="440" />
<img src="https://github.com/hagglunr/EECS441-WolverineWildForce/blob/main/assets/mvp_search_searching_room.png" width="200" height="440" />
<img src="https://github.com/hagglunr/EECS441-WolverineWildForce/blob/main/assets/mvp_search_complete.png" width="200" height="440" />


* Begin Navigating:
  * The user can start navigating or attempt to reposition themselves
  * If the user presses the start button then their position will be reflected by a red dot that moves with them
  * **Justification:** Usability tests showed that participants found navigation intuitive. There were no direct tests on using the start button, but using the start button was an afterthought for many users with the mockup we have.
<img src="https://github.com/hagglunr/EECS441-WolverineWildForce/blob/main/assets/s5.PNG" width="200" height="440" />


* Reposition:
  * Tell the user how to reposition themselves with a pop-up screen
  * When the user is finished repositioning themselves, then they can hit "Done"
  * **Justification:** our usability tests showed that participants had trouble using the repositioning feature. Only one participant was able to figure out how to reposition themselves. We, however, felt that repositioning was an interesting feature for users, so we decided to balance these ideas we would  give specific directions for repositioning the user
<img src="https://github.com/hagglunr/EECS441-WolverineWildForce/blob/main/assets/s10.PNG" width="200" height="440" />
<img src="https://github.com/hagglunr/EECS441-WolverineWildForce/blob/main/assets/s11.PNG" width="200" height="440" />


* [Navigation:](https://github.com/hagglunr/EECS441-WolverineWildForce/blob/main/MapDisplay/app/src/main/java/edu/umich/mwassink/mapdisplay/DisplayActivity.kt)
  * The user will walk around and their dot will move based on their movement
  * They will be able to find direction based on the response of the app
  * **Justification:** Based on our usability tests, 6/6 people were able to navigate using this method to the destination in a reasonable time. Both mockup designs used this method of navigation.
<img src="https://github.com/hagglunr/EECS441-WolverineWildForce/blob/main/assets/s6.PNG" width="200" height="440" />
<img src="https://github.com/hagglunr/EECS441-WolverineWildForce/blob/main/assets/s7.PNG" width="200" height="440" />

* [Destination Reached:](https://github.com/hagglunr/EECS441-WolverineWildForce/blob/02a1f0cda6489c8227281ae0f82d4a1029da8c14/MapDisplay/app/src/main/java/edu/umich/mwassink/mapdisplay/MainActivity.kt#L66)
  * Once the user has reached their destination, they will be notified by the app
  * **Justification:** Users performed better in our usability tests when there were fewer buttons. For example, in mockup A, one of the users was unable to find the "End Navigation" slower because of all of the other buttons on the screen at the time. As such, the destination reached is large and only has one option, which takes it to the front screen.
<img src="https://github.com/hagglunr/EECS441-WolverineWildForce/blob/main/assets/s8.PNG" width="200" height="440" />








