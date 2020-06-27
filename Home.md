**Menaka 3D reloaded**

Welcome to the 2.0 edition of the Cube sketch. The 1.0 edition was a grand successs but its time has come. There are many enhancements we can make 
to the sketch and this wiki will contain details of the enhancements, which ones have been taken up for development, tracking progress and closure.

First we will see what is lacking in 1.0 sketch

* The Cube is hollow. It needs to be made solid
* The Cube is difficult to position. The coordinates are arbitrary and hard coded in many places. Changing the size of the cube means
changing all the coordinates which is cumbersome
* It is not complete. It is almost 95% complete. But I believe some part is left unfinished that needs fixing.
* The Cube doesn't use the Quaternion. The Cube was written at a time when computer graphics was in its infancy. Since then a number of new 
technologies have been developed that the Cube is missing
* The Cube does not take into account camera or world coordinates or does not have provision for camera

Now we will see what new features we can add or should we say applications of the cube.

* Use the Cube as a canvas
* Use the cube as a building block
* Use the cube as a tool for machine learning
* Use the cube to build a quantum computer

The list goes on and whats more. The items on the list have immense worth and practically priceless.

Now for the breakdown

What needs changing and where

Positioning the cube

This is the header or setup code.

The releavant code is

int scalefactor = 80;
int CUBESIZE = 3;

//canvas size
  size(640, 580, P3D); 

  translate(width/2, height/2, -30);
    
  scale(scalefactor);

Its a 3x3 cube scaled by 80 and positioned at the center of  the canvas size

640x580. I believe the processing is doing auto layout as we have not specified the 

size of our cube, just the scale factor. I measure the cube width as 320 pixels wide.

The original size is therefore 1/80 * 320 = 4. The cube is 4 pixels wide initially but scaled by 80.


























