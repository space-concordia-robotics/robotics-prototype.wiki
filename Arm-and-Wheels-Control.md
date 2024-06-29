# High Level
This describes the current system, it will likely be rewritten by a new member very soon.

![Diagram showing arm and wheels control](https://lh3.googleusercontent.com/u/0/drive-viewer/AKGpihZl8_KVdMZUchplVbI7sq5M1z6oD6tMMcyIHHm_V4hUF-oMCu9iXD08NB--jlHAwDzANozStTBE26nZqGVfQX6s_Jpra5XQwv8=w1850-h968)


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
