# Argus
Hello there! I am Jyotiraditya, a 13-year-old (as of me writing this on 14/11/2026) who is interested in electronics, 3D printing/modelling, mechanics, software and avionics! I recently started working on a project, which is in fact my first ever electronics project, called Argus. <br>
The project is open-source by MIT License.<br>
I had really been thinking about making a project, and I was confused between 2 options. They were a desk robot with a mic and a speaker for AI integration, and animatronic eyes with cheap components. After some thinking, I decided that I can merge these two projects into one! And there you have it, Argus was born. Argus is _planned_ to be a robot with animatronic eyes, with a mic, a speaker, a camera on each eye and a pan-tilt neck (maybe even more features if time allows and I don't lose interest). Argus is split into 4 versions rather than an all-in project. The versions are listed below

## Version Mapping

### V1 Birth:
The birth of Argus! For V1, it would just be simple animatronic eyes, inspired from a push-rod mechanism, something like this:<br>
<img width="293" height="263" alt="image" src="https://github.com/user-attachments/assets/1f546085-8577-4a02-b01a-db4efde0a644" /><br>
The key difference between the mechanics shown in the image and my mechanics, is that the one in the image uses a 6-servo mechanism (Each eye has 3 servo motors, one for X, one for Y, and one for the blink). I'll be using a 5-servo mechanism (two independent X-axis servos for each eye, one unified Y-axis servo for both eyes and two independent servos for blinking each eye separately), as humans don't move the Y-axis of their eyes independently, but they do for X-axis when focusing on something close. Therefore, I have planned the mechanism to best match human eye movement. The motors used will be MG90S servo motors. The microcontroller will be an ESP32-S3 DevKitC. For now till V2, it will be controlled via a Bluetooth connection to my phone.

Hardware:
- ESP32-S3 DevKitC
- 4x MG90S

### V2 Kinesis:
Argus gains a pan-tilt neck! It would now be able to look around more than just its eyes' field of view. This would be a really good feature which would add up in V3 and V4. The neck will use two MG996R servo motors for movement. 

Hardware:
- 2x MG996R

### V3 Speech:
Argus is now a speaking, listening and thinking robot rather than just a kinematics project! This version will make Argus a really great project which will combine software, mechanics, 3D printing, electronics and AI all into one! It will use 2 INMP441 microphones, one towards the left and one towards the right. Why two? The INMP441 is a single-channel microphone, which means it will not be able to understand _where_ the sound is coming from. Hence, two INMP441s tell the robot where the voice is coming from, allowing it to face towards the person. The amplifier used will be MAX98357A, paired with a standard 3W 4Ω mini speaker. Now the cool part, Argus will use a local AI model to process and reply to whatever the person speaks to it, and also have thoughts sometimes. But wait! I don't have those expensive Raspberry Pi boards, neither do I want to buy one solely for this project. So, the robot will be connected to my laptop and stream data to it directly. The local AI model will run on my laptop, and stream back the information to the robot. And voila! Argus is now your companion. You can expect Argus to look similar to this when V3 is finished:<br>
<img width="194" height="269" alt="image" src="https://github.com/user-attachments/assets/68abb20b-bf25-4c56-b070-d506d2ab434b" /><br>
(Maybe not that creepy and with two INMP441s rather than three as shown in the photo)

Hardware:
- 2x INMP441 microphones
- MAX98357A amplifier
- 3W 4Ω mini speaker

### V4 Vision:
The final version of Argus, after which I would plan to retire it and start working on something else. Inspired from MIT's Kismet robot, Argus will now have two cameras (one for each eye), mounted inside the eyes' pupils. The camera used will likely be a OV2640, used with the ESP32-CAM board. It's a really great upgrade, and allows Argus to track objects and people, and also comment on things it sees with its AI. Here is a photo of MIT's Kismet robot:<br>
<img width=200 alt="image" src="https://github.com/user-attachments/assets/1cd06087-9be8-46d8-840b-1434ab607919" style="height: auto;"/>

Hardware:
- 2x OV2640 cameras
- 2x ESP32-CAM 

## Current Progress and Latest Devlogs

For the full devlog from the beginning till the latest, view [DEVLOGS.md](DEVLOGS.md). These are the latest three devlogs below.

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
