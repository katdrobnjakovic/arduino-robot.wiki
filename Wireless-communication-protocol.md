This is the outline of how the wireless communication between the Java server and the robot client.

#Commands

##Move forward
###Java side
* Command number: 1
* Parameters: distance in cm, int, 0 to 20
* Expected return: a "done" message

###Robot side
* Command character: 'f'
* Parameters: distance in cm, int, 0 to 20
* Expected behaviour: the robot moves forward the distance
* Expected to return: a "done" message

##Move backwards

###Java side
* Command number: 2
* Parameters: distance in cm, int, 0 to 20
* Expected return: a "done" message

###Robot side
* Command character: 'b'
* Parameters: distance in cm, int, 0 to 20
* Expected behaviour: the robot moves backwards the distance
* Expected to return: a "done" message

##Turn Clockwise

###Java side
* Command number: 3
* Parameters: angle in degrees, int, 0 to 359
* Expected return: a "done" message

###Robot side
* Command character: 'r'
* Parameters: angle in degrees, int, 0 to 359
* Expected behaviour: the robot turns right the number of degrees
* Expected to return: a "done" message

##Turn Counter Clockwise

###Java side
* Command number: 4
* Parameters: angle in degrees, int, 0 to 359
* Expected return: a "done" message

###Robot side
* Command character: 'l'
* Parameters: angle in degrees, int, 0 to 359
* Expected behaviour: the robot turns left the number of degrees
* Expected to return: a "done" message

##Read Distance to Nearest Object

###Java side
* Command number: 5
* Parameters: NONE
* Expected return: A distance to the nearest object in cm

###Robot side
* Command character: 'p'
* Parameters: NONE
* Expected behaviour: the robot pings the object directly in front using the sonar sensor
* Expected to return: A distance to the nearest object in cm

##Read Temperature

###Java side
* Command number: 6
* Parameters: Unclear - need to ask TA
* Expected return: A temperature (or possibly multiple temperatures?) in degrees celsius 

###Robot side
* Command character: 't'
* Parameters: Unclear - need to ask TA
* Expected behaviour: the robot measures the ambient (or possibly more?) temperature
* Expected to return: A temperature (or possibly multiple temperatures?) in degrees celsius

#Proposal for Simple Character-Based communication protocol
##Basic flow
1. The user selects a command on the Java CLI.
2. The user enters a parameter, if the command needs it
3. The Java program creates and sends a command string to the robot.
4. The robot parses the first character of the command string.
5. The robot knows if the command needs a parameter or not, and parses the single argument in the command string.
6. The robot executes the command
7. The robot replies with a done command string, which may or may not include a single argument.

##Command strings
The basic command string is as follows:
`c #\0` The "c" is a single character, and the # is an parameter, "\0" is the null character, indicating the end of the parameter (and therefore end of the command string).

<table>
<tr><th>Command</th><th>Character</th><th>Parameter</th><th>Direction</th></tr>
<tr><td>Move forward</td><td>f</td><td>int 0-20</td><td>Java to robot</td></tr>
<tr><td>Move backwards</td><td>b</td><td>int 0-20</td><td>Java to robot</td></tr>
<tr><td>Turn right (clockwise)</td><td>r</td><td>int 0-359</td><td>Java to robot</td></tr>
<tr><td>Turn left (counter clockwise)</td><td>l</td><td>int 0-359</td><td>Java to robot</td></tr>
<tr><td>Read Distance</td><td>p</td><td>NONE</td><td>Java to robot</td></tr>
<tr><td>Read Temperature</td><td>t</td><td>?????</td><td>Java to robot</td></tr>
<tr><td>Done command string</td><td>d</td><td>Depends on originating command</td><td>robot to Java</td></tr>
<tr><td>Done command string with result</td><td>w</td><td>Command is done and there is a result value in the message</td><td>robot to Java</td></tr>
<tr><td>Error command string</td><td>e</td><td>Message String</td><td>robot to Java</td></tr>
</table>