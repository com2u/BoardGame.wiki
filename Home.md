A simple html board game engine

I want to have a simple website which can display the components of a board game. I want to safe space in my luggage when I go into holidays and have my games with me as a virtual board. For cards or dices I will us the real one. 
The board game consists of three components: background image, component image and component json.
The background should be always the background of the website. This is the board.
The component image is one image which needs to be spitted into several sub images based on the json definition.
The components should be added on top as smart objects. The start position of each component is defined in the json file. Maybe components can be on top of each other. 
You can move the components by drag&drop on the board. 
When an component was clicked provide a handle to rotate the object.
During moving or rotation of the component the component should be displayed.
On the bottom of the web site add a button “Save” the button will update the component positions in the component json file. 

![](https://agora-file-storage-prod.s3-us-west-1.amazonaws.com/workplace/attachment/9085751582434075201?response-content-disposition=inline%3B%20filename%3D%22Carcassone.png%22%3B%20filename%2A%3Dutf-8%27%27Carcassone.png&X-Amz-Security-Token=FQoGZXIvYXdzELr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaDGRwoJv87BIMMgzbqCK3AxQTD9LnjAIKBHlezPend4yzYL14l2O0icSJEo%2BxferLlnIRXWOhtUJ2FCvMfo5SH5vluePAVWyDSRvAvsqFaeaUEDjPq%2Fd5d8RxkNwJWMzy8zpoYMfDgoX85R9QhZhb6oOBPsp7Ut3ArrLNAmECUz42gOFKxyoKj%2F83iGIQTuTjE0idrCa01R0cj%2FryGbhOhrEpMm5Vg3e1wWyDXrCUJ7oYTeLk8tyim8GsCR%2FHm9Szyfd9vyvEgdsJE2YWGmDeqg8wFtV%2BHHqaQg%2Fyt2o4GxGKK0MMHMAl9XHydBfNhXpbpSI1AluLhkofN%2B9GLJ8tV%2F0VbM7Qxq2T2TNfqZGAnW22Kg1ZYv8UcVRhoWgsBsBMI%2FtCQkbfz938eTn7rc9I7W%2FZPhl0ucjfxVO7H292e0qeWY4sK4s83HcsKF9wsWkngVY4HEqxWYAC4InR4Y2j8Pf74IBvYZZv%2Fk3M8Egi%2FR1EeUUuuGO6L4cX3wvrptbG5HVnumpiBpc2ncH%2BOEGkDClGuxP2TfvnV8zeSDvMwFltdHm%2Fi3d5SWz4cMtkFeKh%2FL6shcGoISKMXkg%2FA6Ot0jh2d3qGX4EomP6o2wU%3D&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20180808T024211Z&X-Amz-SignedHeaders=host&X-Amz-Expires=599&X-Amz-Credential=ASIA2YR6PYW5ZHXT4TJD%2F20180808%2Fus-west-1%2Fs3%2Faws4_request&X-Amz-Signature=e2926c0038be0d990534c01acc2a6da3e8056082dda1b5ad68276836a3d91496)

Some component consist of stack images. Each image for the stack is defined as sprite. The sprites will be added to the component. When double click a component the next image of the stack will be shown. When the stack size was reached it will start from the beginning. 
Add a type and a category to the components. The type can be "stack" or "piece". 
A “piece” is always on top of a “stack”. 
With the type “stack” an area can be defined where components can be shuffled. A control to shuffle the components a control is needed. Shuffle will change the display order of the component. To do this each component has a z order. 
A reset" button - moves all "piece" items with same "category" as stack to the location of the "stack" 
A "shuffle" button - randomizes "z" coordinate for all "piece" items with same "category" 
On the bottom of the web site add a button “Undo”. This button should undo the last user operation. For the undo operation is a stack of the history. By pressing undo several times the game goes several steps backwards. 
It should be possible to load a background image, component image and component.json file to create a new game.

"sprites": {
	"tiles_container": {
      "x": 459,
      "y": 219,
      "width": 101,
      "height": 101
    },
    "back": {
      "x": 0,
      "y": 240,
      "width": 80,
      "height": 80
    },
	"tile1": {
      "x": 0,
      "y": 0,
      "width": 80,
      "height": 80
    },
...
"components": [
    {
      "type": "container",
      "category": "tile",
      "name": "Tiles Container",
      "location": {
        "position": {
          "x": 50,
          "y": 50,
          "z": 0
        },
        "rotation": 0
      },
      "backgroundSprite": "tiles_container"
    },
	
	{
      "type": "piece",
      "category": null,
      "name": "Player1.1",
      "sides": [
        "back",
		"tile1"
	   ],
      "currentSide": 0,
      "location": {
        "position": {
          "x": 0,
          "y": 0,
          "z": 0
        },
        "rotation": 0
      }
    }
...
 ]
}
