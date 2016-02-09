The code is sent from the browser to the server and from the server to the robot using a JSON encoded structure.

Here is a simple example: 

    {"Code":[
        {"MoveForward":"20cm"},
        {"Turn":"Right45"},
        {"MoveForward":"UntilBlackFloor"},
        {"FollowLine":"UntilWall"}
    ]}