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

640x580. 640x480 is a better aspect ratio and also the standard. I believe the processing is doing auto layout as we have not specified the 

size of our cube, just the scale factor. I measure the cube width as 320 pixels wide.

The original size is therefore 1/80 * 320 = 4. The cube is 4 pixels wide initially but scaled by 80. The height is 292 which gives a width of 3. This agrees with the screen aspect ratio of 3/4.


Screen Elements

Now there are some buttons on the screen also there is a mouse listener whose coordinates are hardcoded.

There is row of 3 pushbuttons. The starting coordinate is (0, 111) to (77, 29). There is also a buttonoffset.

    int buttonOffset = 175;    

The button positioning is done using

          x1 = xo1 + buttNo * buttonOffset;
          x2 = x1 + buttonWidth;

          y1 = yo1;
          y2 = yo2;

The paint code adds a further translation
        translate(111, 471, 0);

The button text is also positioned as follows

        int val1 = 12;
        int val2 = 41;
        if(this.buttonNo == 0) {
            val1 = 12;
            val2 = 41;
        } else if(this.buttonNo == 1) {
           val1 = 181;
           val2 = 41;
        } else {   
           val1 = 354;
           val2 = 41;
        }
    
        text(btnText, val1, val2);  

The mouse listener coordinates are

  if(mouseX > pbstart.getX1() + 111 && mouseX <= pbstart.getX2() + 111 &&
        mouseY  > pbstart.getY2() + 471 && mouseY <= pbstart.getY1() + 471) {
       println("start pressed");
       revolveCube = "start";     
   }

  if(mouseX > pbpause.getX1() + 111 && mouseX <= pbpause.getX2() + 111 &&
        mouseY  > pbpause.getY2() + 471 && mouseY <= pbpause.getY1() + 471) {
       println("pause pressed");
       revolveCube = "pause";     
   }


  if(mouseX > pbstop.getX1() + 111 && mouseX <= pbstop.getX2() + 111 &&
        mouseY  > pbstop.getY2() + 471 && mouseY <= pbstop.getY1() + 471) {
       println("stop pressed");
       revolveCube = "stop";     
   }

  if( (mouseX > cube.getCubeLeftXord() && mouseX <= cube.getCubeRightXord()) &&
         (mouseY > cube.getCubeTopYord() && mouseY <= cube.getCubeBottomYord())     
               )    
           insideCubeBounds = true;  

The last check above checks whether we are inside cube bounds.

More hardcoded coordinates.

class Frame used to draw overlay arrows.


Solid cube

Do we need this? Drawing faces that are not visible is against basic Graphics tenets. But Physics of the body will differ depending on whether the faces 

are drawn or not. A hollow wheel rolls slowly down an inclined plane than a solid wheel of the same mass. Also it is easier to crush a tin can than a 

can of tuna. In programming, we could hack this so we treat our cube as solid. But then how do we distinguish solid from a real hollow can? Point to

ponder. The right thing to do would be to provide this but retain  the option of removing the unseen faces anytime necessary.











 





















