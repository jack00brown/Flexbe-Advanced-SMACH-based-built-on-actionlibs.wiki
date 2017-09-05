Welcome to the Flexbe-Advanced-SMACH-based-built-on-actionlibs wiki!










 # Flexbe: Advanced SMACH-based built on actionlibs
 
 
## Navigation
1. <a href="#Summary">Summary</a>
2. <a href="#Video">Video</a>
3. <a href="#Quickstart">Quickstart</a>
4. <a href="#Structure">Structure</a>
5. <a href="#FAQ">FAQ</a>
 
<br />
 
<a name="Summary"></a>
 ### Summary
 　　　 Flexbe is an advanced state machine interface that builds on SMACH.I will use flexbe as a controller of baxter for picking and placing.
 
<a name="Video"></a>
 ### Video
      /
 
<a name="Quickstart"></a>
 ### Quickstart
 
 #### ---------first-----
You should download FlexBE:
                               roscd && cd ../src
                               git clone https://github.com/team-vigir/flexbe_behavior_engine.git 	
 
 #### ---------second-----
 
 Now build your workspace and source its setup.bash.
 Create your project in specifical folds: 
                               rosrun flexbe_widget create_repo [your_project_name]                              

 #### ---------third-----

The user interface of FlexBE is provided as Google Chrome App. 
To have Chrome or Chromium installed,In the FlexBE repo you just cloned, you will find a file called FlexBE.crx. This is the packed Chrome app. Simply navigate in Chrome to your extensions page (chrome://extensions/), grab the file, and drop it there.

Then you can start flexbe in offline mode: 
                               roslaunch flexbe_onboard behavior_onboard.launch  (means just run flexbe nodes without UI)
Launch control station:        roslaunch flexbe_widget behavior_ocs.launch  (means just launch UI based on Google Chrome App without node)

integrated launch file:        roslaunch flexbe_onboard behavior_testing.launch(you can find status being connected in top left corner)

#### ---------fourth-----

You can run flexbe,and set configuration(include mainly source path).After that you can choose behavior and state for using.

#### ---------fifth-----

All of procedure is supported by python.More details of operation can be finded in website:http://philserver.bplaced.net/fbe/discover.php.

#### ---------sixth-----

I divided pick and place project to eight parts:
         1.initialize_robot_state;
         2.example_state
         3.input_object_state
         4.transformation_state
         5.move_to_goal_state
         6.catch_box_state
         7.place_box_state
         8.example_action_state
         9.back_to_start_state

I'm sorry for only completing first part,will update later.

<a name="Structure"></a>
 ### Structure
      First,to install flexbe;secondly,you need to configurate operation environment of flexbe;then creat your own project being consisted of many states you make;finally you run and control it.
 

<a name="FAQ"></a>
 ### FAQ
      If you have any question, please send email to birl_jack_gdut@outlook.com .

Question I have met: Flexbe can't find states I have made
           Solution: name of state is just supported by lowercase