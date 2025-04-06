Welcome to my ionic thruster page!

I'm pretty new to GitHub and decided to make an account to showcase the timeline and progression of my projects. This is the ion thruster! I recently got really into plasma physics and electric propulsion for spacecraft and satellites while studying, so I decided to make my own! 


Here is my first circuit that I designed to showcase the full path until it gets to the electrodes. I wanted to try and build/design everything totally from scratch to test my engineering capabilities. I am using a 555 timer to change the DC into a pulsed signal so it can dump its magnetic field and multiply across a flyback transformer. From there, it will go into a Cockcroft-Walton Multiplier to step up the output of the flyback transformer (~5kV hopefully), and double it each stage all the way up to 30kV. From there, we will create lightning ⚡. Using the F=1.44/((r1+2r2)C) formula, I picked a .01uF capacitor to try and aim for 75-80kHz depending on the potentiometer settings I figure out work the best.
![image](https://github.com/user-attachments/assets/34af1cfa-2126-499f-ac3d-1a07eb9d63c1)


1 Week later (for parts arrival)...

Preliminary testing of the 555 driver circuit looks good! It took me way longer than I'll admit to figure out I put the wrong capacitor in which is why my LED wasn't flashing.

https://github.com/user-attachments/assets/c202d3bb-d96d-43f5-8927-7bf79a7e4c81

Now, onto the flyback transformer! I spent a lot of time on this 3d model and redesigned it probably 5 times before I got to a look and feel that I liked for my secondary winding. Got a bunch of experience in OnShape!
![image](https://github.com/user-attachments/assets/fab83654-7a6a-4651-b95d-f1dcf7cad20f)


The plan is to have 5 sections split up into roughly 500 turns per section. I have a variable power supply that I'm going to be testing out the range and results of different input voltages to see the lower limit that I can achieve a corona discharge. I did all my calculations at the top side of my power supply (30V DC) to try to aim for 30kV. 30V input x(2500 turns/15 turns)=5kV. I still haven't figured out how I'm going to coat it in epoxy yet. Once I finish winding it, I'll need some type of thin stiff plastic or something I can use to wrap around the coil so I can pour epoxy into it. More on that later. 


Here is an image of the stand I plan to use. It's got about a 20-30mm gap between electrodes depending on where I place the aluminum sheets I am going to cut up and roll to fit into the holes. 

![image](https://github.com/user-attachments/assets/59f0836f-075c-4619-bf69-9cfaedd24fa5)

Alright! I decided to go all in and try and design some PCB's instead of just using a ProtoBoard. This is nothing special, and I'm sure I could've done things better in a lot of ways, but for my first time, I'm pretty proud of it! I'm continuing to learn and fall more in love with this subject, and that's all a girl can ask for.

Here is my first PCB design, which is the main 555 timer circuit driver for the flyback transformer. 
![image](https://github.com/user-attachments/assets/d51f0124-f158-42f2-914f-248a6c56b802)
![image](https://github.com/user-attachments/assets/ece4ea2b-150e-475e-9b78-c981825fb54a)


Here is the second design, my Cockcroft-Walton multiplier!
![image](https://github.com/user-attachments/assets/2cc740d5-67f8-467f-944e-e424c65e8df0)
![image](https://github.com/user-attachments/assets/0dda1284-4042-496e-87f9-01506ff11643)
