## Run

First launch the people tracking:

`` roslaunch people_follower people_follower.launch ``

Then to start the people tracker publish:

`` rostopic pub /people_follower/follower/event_in std_msgs/String "data: 'e_start'" ``