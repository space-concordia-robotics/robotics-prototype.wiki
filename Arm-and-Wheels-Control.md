# High Level
This describes the current system, it will likely be rewritten by a new member very soon.

![Diagram showing arm and wheels control](https://drive.google.com/file/d/14olDETya_vZa0kE13YXBozFw0K1pl7Qw/view?usp=drive_link)


# Low level
Currently (pending a rewrite in progress by Tung) the arm_controller_node handles this, it is subscribed to /joy and sends serial messages on /dev/ttyTHS0. 
Motor directions: 
0: positive is clockwise (as viewed from top)
1: positive is counter clockwise (as viewed from rover’s left side)
2: positive is counter clockwise (as viewed from rover’s left side)
3: positive is counter clockwise (as viewed from rover’s left side)
Serial message format:
0x4E
0x18 (indicates 24 bytes payload)
24 bytes representing 4 floating point values in the range from -1024 to 1024
0x0A

Messages can be received also on /arm_values. This is a float array, in range from -1 to 1.
