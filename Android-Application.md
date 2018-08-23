# How To Connect
* Upon first start up you will be prompted to enter a username and email. The username will be how the therapist will identify the patient and the email is for the therapist to receive therapist updates
* Then select the 'Connect to HERO' button
* Click scan and wait until your phone as found and connected to the HERO robot (make sure the HERO robot is turned on while scanning). You will be then taken back to the main screen.
<br>
The app will auto connect with the Bluetooth Low Energy peripheral that advertises the name being "LegoHERO" (because of robot at the time). To change this or make sure connects to the robot both the arduino code must have 
<code>BLE.setLocalName("LegoHERO")</code>
and within the android code you must have 
<code>public static final String HERO_NAME = name;</code>
to initialize the code with what the app is searching for

# Voice Control
Voice control currently has three modes you can put the HERO robot into
1. Open - Motor extends and causes the hand to be opened
2. Close - Motor retracts and causes the hand to be closed
3. Relax - Halfway between open and close to allow for the hand to be put in comfortable position for taking off and putting on the glove<br>
<br>Within the code there is the class VoiceControlNoWords that when implemented allows for a voice command setting with only Open and Close that will toggle on response to sound. This mode is designed for non-verbal patients which would not be able to utilize the regular Voice Control
<br><br>

# Grasp Control
By going to the Daily tab (second from the left) you are able to change the limits of the extension and contraction of the HERO robot. By clicking on 'Extend' then pushing the up arrow will decrease the distance the the motor extends and cause the hand to not open as far. The same effect happens, but for decreasing the grasp, when you select 'Contract' <br>