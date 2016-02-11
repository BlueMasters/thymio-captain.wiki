The code is sent from the browser to the server and from the server to the robot using a JSON encoded structure.

Here is a simple example: 



	{  
	   "Code":[  
	      {  
	         "action":"MoveForward",
	         "param":"20cm"
	      },
	      {  
	         "action":"Turn",
	         "param":"Right45"
	      },
	      {  
	         "action":"MoveForward",
	         "param":"UntilBlackFloor"
	      },
	      {  
	         "action":"FollowLine",
	         "param":"UntilWall"
	      }
	   ]
	}