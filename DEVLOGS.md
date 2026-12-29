# Devlogs
Just to log my progress and any important information for future.

### Printed Prototype 4.1 [29/12/2026]
Just thought that the socket was too loose, so I made it smaller by 0.2mm. It's perfect now.

### Printed Prototype 4 [29/12/2026]
I am back after exams and competitions! So, I printed prototype 4, and, its absolutely perfect. There's room for the camera, the socket fits and it moves like butter! Same problem with the thread as Prototype 3, but that's not a problem as I am going to use heat-set inserts and screws for the original one, not 3D-printed threads. I am really considering to move to a 5-servo mechanism (two independent X-axis servos for each eye, one unified Y-axis servo and two independent blinking servos for each eye.) I am thinking about this as humans can move their eyes independently in X-axis when focusing on something close, which will be useful for V4 when cameras are added. Now I need to work on the blinking mechanism. Wish me luck!

![Prototype 4 CAD](Argus_Media/Prototype_4_CAD.png)<br>
![Prototype 4 at work](Argus_Media/Prototype_4.jpeg)<br>

### Printed Prototype 3 [15/11/2026]
So... Prototype 3 broke when I tried to pop in the eyeball. The snap-fit joint's tolerance is too low for this one. Here's some things that need to be improved in Prototype 4:
- The thread tolerance is too low, it didn't manage to get all the way in (only about 20% of the thread went in). Maybe this was more of a print issue as the female thread on the stand seems to be printed not very properly inside. In fact, I think i should get rid of the threads.
- Make the snap-fit joint's tolerance higher.
- The supports are stuck inside the dome. Somehow, supports were needed for prototype 3 but not prototype 2. I think this is a slicer setting error rather than CAD error.
- I added literally 6 wall loops to the ball shaft, but it still snapped. I think this was because of the orientation I printed it in. I'll need to get rid of the thread to print in the correct orientation.<br>

Sad that I couldn't take a picture of the prototype while it was intact.
Again, everyone learns from mistakes!

![The broken prototype 2](Argus_Media/Broken_Prototype_3.jpeg)<br>

### Prototype 3 in CAD [14/11/2026]
I noticed that the socket was too big, and would not allow the cameras to fit in for V4. To prevent headaches later, I decided to optimize it in the prototyping stage itself. 
Just a few hours later, I broke the ball's shaft from the stand. Well, that's another good reason to make another prototype. <br>

![The broken prototype 2](Argus_Media/Broken_Prototype_2.jpeg)<br>

I designed the joint on my software just after that, here are the improvements I did:
- There are now fillets on stress points like the intersection of the ball and its shaft to reduce the chances of breaking.
- The ball and socket joint is now smaller (now about 10mm, compared to prototype 2's 25mm socket), while everything else's size is the same.
- There is now a base below the stand so it can stay upright rather than tipping over.
- The gripping area of the push hooks has been optimised.
- Moved the expanding slots by 45 degrees.
- Added M8x1.25 threads to the stand and ball shaft, so they are removable by just screwing and unscrewing them. Also for better grip on the shaft when trying to pop out the eyeball.<br>

![Prototype 3's design](Argus_Media/Prototype_3_CAD.png)<br>

Hopefully this prints with no problems tomorrow!

### Prototype 2 [13/11/2026]
Prototype 2 is successful! The eyeball moves smoothly without a single problem today. The stand tips over, but that's not the main focus for now.<br>
https://github.com/user-attachments/assets/7eef68d1-a876-4764-abf5-16e7ef737c19 <br>

Improvements noticed:
- The eyeball is now 35mm compared to prototype 1's 25mm eyeball, and the ball and socket joint is now bigger too.
- The stand is bigger as well, but it doesn't seem to fix the tipping over problem either.
- Improved the push hooks' grip area.
- The socket is now cut at a higher angle, which makes it truly snap-fit and allows the socket to hold the ball properly.
- Reduced the number of expanding slots from 16 to 4, and they're bigger as well now.

Sanded down the ball to 600 grit and added a few drops of silicon-based oil on it for even more smoothness.<br>
![Prototype 2's design](Argus_Media/Prototype_2_CAD.png)

### Prototype 1 [13/11/2026]
Prototype 1 has failed. The socket is cut at a wrong angle, which makes it unable to hold the ball. The eye also seems too small right now (25mm). I'll change it to 35mm for later prototypes. The stand tips over as well. Everyone learns from mistakes!
![Prototype 1 printed](Argus_Media/Prototype_1.jpeg)<br>
![Prototype1 1's design](Argus_Media/Prototype_1_CAD.png)<br>

### Schematics Mapping in KiCad [12/11/2026]
After ALOT of brainstorming, I finally decided to use the ESP32-S3 DevKitC as my microcontroller, and mapped it out on KiCad 10.0. Not that I'll make a custom PCB for this or something, but just for reference later.<br>
<img width="496" height="281" alt="image" src="https://github.com/user-attachments/assets/3203a84a-fa8c-48fa-afe6-4b1a7acb40cb" /><br>
You may view the schematics in the Argus_Schematics folder.

### The idea [11/11/2026]
Yes, while this repository was made on 14/11/2026, the idea actually came up on this day. I just made the repository on 14th as that's the day I thought I would let the world know what I am on.

