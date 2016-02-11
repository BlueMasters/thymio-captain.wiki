The code is sent from the browser to the server and from the server to the robot using a JSON encoded structure.

Here is a simple example: 



	{  
	   "Code":[  
	      {  
	         "Action":"MoveForward",
	         "Param":"20cm"
	      },
	      {  
	         "Action":"Turn",
	         "Param":"Right45"
	      },
	      {  
	         "Action":"MoveForward",
	         "Param":"UntilBlackFloor"
	      },
	      {  
	         "Action":"FollowLine",
	         "Param":"UntilWall"
	      }
	   ]
	}