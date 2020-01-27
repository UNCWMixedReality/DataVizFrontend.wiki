# Version 0.75 Update

This refactor more or less organized the structure of the front end scripts to make the project more maintainable, more loosely coupled, and easier to collaborate on. This was accomplished by moving away from scripts to reflect stages of the program, and more towards stratified collections of the core functions of the project.

Below is a flowchart representing an overhead view of how an experiment trial functions from startup to final scoring. Beneath that flowchart I've included a more in depth step by step description of what is occurring at each point. I hope that this is a helpful primer for more thorough understanding of whats happening on the interface side of the stack. With that in mind, this is a wall of text, so I tried to outline it in a such a way that you can jump to the pertinent section you need to know more about, if you're trying to implements something in a specific portion of the stack. As always, hit my slack with any questions :)

# [Flowchart](https://i.postimg.cc/wBd7Lm9w/Software-Flow.png)
![DataViz Frontend Software Flow](https://i.postimg.cc/wBd7Lm9w/Software-Flow.png)

# State Changes and Logical Flow through the experiment
To make things easier, I'm only including screenshots from the GridView interface. For the most part, the logic flow is the same for single photo and grid view, and where things differ I will notate.

## Unity MonoBehaviour.Awake()
Before the program starts, but after all GameObjects are created, any script with an Awake() block is triggered to run. These blocks all contain static initializations for important cross instance variables such as the LinkedList and undoState boolean. A full list of project wide static variables are detailed in the flowchart, but all that is important to grasp here is that we are ensuring that our crucial statics are initialized and ready for value assignment.

## User Login
[![Screen-Shot-2020-01-26-at-10-40-04-PM.png](https://i.postimg.cc/02YBfgvP/Screen-Shot-2020-01-26-at-10-40-04-PM.png)](https://postimg.cc/F7KprB1B)
Next up we have our login state. This is the first interface that a participant meets. Currently there are four UI canvases that the user will interact with: SP_BinaryCanvas, GV_BinaryCanvas, LoginCanvas, and CompleteCanvas, with the option the add a 5th (LoadingCanvas) in the event of poor load performance. These can be seen on the left side of the unity editor in the screenshot below.
[![Screen-Shot-2020-01-26-at-11-04-13-PM.png](https://i.postimg.cc/L5xnK9gL/Screen-Shot-2020-01-26-at-11-04-13-PM.png)](https://postimg.cc/0KJ87qfy)

During user login, the program waits for the user to input a 4 character user pin. Once that is entered, the program sends the user pin (userPin) off to the server, to retrieve the name associated with said pin, as well as a trialID for the upcoming experiment. Once the user verifies that the retrieved name is correct, the LoginManager.cs script (where the above processes are stored) triggers the ExperimentInitalizer.cs script.

## Experiment Initialization
Once the state changes from login to initialization, a few process take place. Computationally, this is the most expensive portion of the program. ExperimentInitializer.LoadTheProgram() is primarily a nanny function, which executes and waits on other scripts. Firstly, we deactivate the LoginUI container, which restricts the user from making any additional keystrokes or button clicks. In the event of poor loading time, this is where a static loading screen would appear to ensure the user that the program is loading. After deactivating the container, ServerToLinkedListPipeline.cs (STLLP) is triggered. A lot happens within STTLP, so it's getting its own subheader below, once its tasks are completed we utilize gridView within ExperimentInitalizer.WhichView() to appropriately activate the Single or Grid canvas. We assign the trialTag to the TagText.text component on each canvas, and then we pass things off to ButtonListener.cs

### ServerToLinkedListPipeline.cs
STLLP's goal is to retrieve the experiment data from the server, deserialize it from JSON, and assign it accordingly to in game variables. STLLP sends a web request to the backend containing the TrialID, and in return receives a JSON array containing the following: a string trialTag, a boolean gridView, and a list of image tasks. The trialTag is the tag that a user will compare the images presented to them against. The gridView boolean is a true/false denotation of whether or not the trial will be utilizing the grid view interface. The list of image tasks contains image objects consisting of a .dds file, a boolean value denoting whether or not the image is correctly assigned to the tag, and a string containing a photo id to link the data back to image.

After retrieving this array from the server, STLLP utilizes the JSON parsing library to de-serialize this information into the LinkedList and ImageTask objects found within ImageTask.cs. STTLP then iterates through the first 7 (in the case of single photo) or the entire set (in the case of grid view) and generates Texture2D objects from their .dds files. Said textures are then loaded onto the GPU.

Finally STTLP assigns the returned extraneous variables (gridView, trialID, and userPin) to their static references within the script. ExperimentIterator.StepGridForward() and ImageDisplay.UpdateGridView() are also called, which we will touch on momentarily. 

## ButtonListener, ImageDisplay, and ExperimentIterator - The Experiment State Cycle
The core of the experiment occurs in a constantly cycling loop between these three pieces. During this process, either the GV_BinaryCanvas or SP_BinaryCanvas will be displayed. An example of the grid view canvas is linked below.
[![Screen-Shot-2020-01-26-at-10-40-28-PM.png](https://i.postimg.cc/GmzgWk9f/Screen-Shot-2020-01-26-at-10-40-28-PM.png)](https://postimg.cc/BjLCDPT5)

__ButtonListener.cs__ is attached to all of the onscreen buttons. The exact layout of these components will be touched on in the accompanying wiki: DataVizFrontend Component Hiearchy. ButtonListener is responsible for receiving this input, scoring said input when applicable, and passing traversal commands to ExperimentIterator. 

__ExperimentIterator.cs__ handles all LinkedList traversal during the experiment trial. _Important Note: outside processes can traverse the list as one would normally (simply pointing a deatached node at the head and using node.next to move forward). ExperimentIterator specifically handles the manipulation of what I call the sliding scale nodes (LDP,CDP,REN, and PEN) as well as the loading and unloading of textures form the GPU._ While on the topic, lets define those sliding scale nodes real quick.

### Sliding Scale Nodes
These are nodes, indexed at specific points, to allow the efficient loading and unloading of textures from the GPU. I call them the sliding scale, but a good way to think of them is a train car, with the LinkedList being the track. LDP is the caboose, and PEN is the engine.

Location and Assignment of sliding scale nodes in Single Photo:
* LDP (Last Displayed Photo) : Always the index directly behind CDP
* CDP (Currently Displayed Photo) : The node containing the image currently being decided upon
* REN (Rendered Edge Node) : The node 5 steps ahead of CDP. The farthest rendered node in the list
* PEN (Planned Edge Node) : The node 7 steps ahead of CDP. The farthest planned node to be rendered onto the GPU

Location and Assignment of sliding scale nodes in Grid View:
* LDP : Ten steps behind CDP, pointed at the node which was the previous grid's CDP
* CDP : Node 1 of the current 10 nodes being presented onscreen
* REN : Node 10 of the current 10 nodes being presented onscreen
* PEN : 1 Step behind CDP, pointed at the node which was the previous grid's REN

ExperimentIterator abstracts away all of the traversal, loading, and unloading calculations necessary and presents 4 publicly accessible options: StepGridForward, StepGridBackwards, StepSingleForward, StepSingleBackwards. These functions will handle all of the list traversal, and will also trigger the end of experiment process once the end of the list has been reached.

__ImageDisplay.cs__ handles all functionality related to updating the RawImage containers to reflect the current state of the linked list. A relatively easy process in the Single Photo interface, it is a bit more verbose in the grid view interface. As grid view decisions are notated with red x overlay, but not scored until the complete button is selected, ImageDisplay manages the saving and restoring of states for those overlays in the event of a step backwards for undo purposes.

## Score And Instruct
The final portion of the puzzle is ScoreAndInstruct.cs. This portion of the program is initiated once the LinkedList reaches it's last node. At this point, the BinaryCanvas is deactivated and replaced with the CompleteCanvas. This canvas shows the users aggregate score for that trial (calculated within ImageTask.cs) and prompts the user as to what to do next. During this prompt, it passes the LinkedList object to the JSON Parser for serialization, at which point the serialized JSON is sent back to the web server for final scoring and storage.

## Well Friend, we've reached the end of the road
It's important to note that this is a living document, and I will most likely update it in the future. I will attempt to make note of those updates here, in case you're checking back in for a quick reference. Since this page is heavy on c# scripting information, I've also drafted up a short wiki entry about the structure of various in game buttons and prefabs, to help with the physical unity side of things.

The code itself has been commented thoroughly. If you feel like I glossed over something in this wiki, I'd encourage you to check out the referenced scripts. Examples such as the process of restoring overlay state after a grid view undo have been commented from top to bottom (that was a fun problem to tackle!).

Some things are accepted as common knowledge in this wiki, such as the underlying linked list data structure. If you're completely new to the project, I've written about this before in some previous diagrams found in the OneDrive. If you're having trouble finding those, message me in the slack @sethangell.