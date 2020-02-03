## General Attributes Each Scene Needs
- [ ] For now, environment can just be a plane for the floors, with no walls (we can add something quickly once they're both complete)
- [ ] A floating panel which can be used to display information
	* Greeting
	* Tag
	* Progress bar (maybe)
- [ ] An input system based off of the MRTK Input Spec
	* Dragging should be implemented by holding the trigger of the vive controller
- [ ] They will not include teleportation or locomotion. Simply they will be a standing only - room scale boundary. This should be built to the MRTK boundary spec
- [ ] A keyboard implementation which would allow the user to type in a pin (should be found in the MRTK building blocks)

## Single Photo View
The overarching tasks that should be accomplished by the scene alone (without the base scripts that power the project) would be the following:
* The ability to select the Main image container and drag it around the screen
* A listener placed on both the Correct and Incorrect containers which can detect when the Main photo has made contact with them (been dragged into them)
* A listener on the LDP container which can detect when it has been dragged into the Main container

### Scene Specs
- [ ] A GameObject which will contain the Currently Displayed Photo
	* Should have a manipulation handler for movement
	* Should have a RawImage component for image display
	* Should have a position component for movement and positioning
	* A RigidBody or some other physics component for GameObject contact detection
- [ ] A GameObject (could be a bucket or container) representing Correct photos 
	* Should contain a position component for positioning 
	* A RigidBody or some other physics component for GameObject contact detection
- [ ] A GameObject (could be a bucket or container) representing Incorrect photos 
	* Should contain a position component for positioning 
	* A RigidBody or some other physics component for GameObject contact detection
- [ ] A GameObject which will contain the Last Displayed Photo
	* Should have a manipulation handler for movement
	* Should have a RawImage component for image display
	* Should have a position component for movement and positioning

## Grid View
The overarching tasks that should be accomplished by the scene alone (without the base scripts that power the project) would be the following:
* A button listener which can be assigned to a GridImageObject, which can detect a trigger pull from the user on said object
* The ability to click on an "undo" and a "complete" button

### Scene Specs
- [ ] A GameObject which will contain the Photo Grid
	* Should have a position component for movement and positioning
- [ ] A GameObject which will be used to display a photo within the grid
	* Should contain a RawImage component to display the image with
	* Should contain a panel, or some other component which contains an Image Component, which can be used to display the "incorrect" overlay
	* A RigidBody or some other physics component for GameObject contact detection
- [ ] A GameObject which consists of a button for moving forward in the project ("complete" button)
	* Should contain a position component for positioning 
	* A RigidBody or some other physics component for GameObject collision detection
- [ ] A GameObject which consists of a button for stepping backward in the project ("undo" button)
	* Should contain a position component for positioning 
	* A RigidBody or some other physics component for GameObject collision detection