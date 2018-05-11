# Final Personal Project Report
## ECE 387 C Fengwei Yu Spring 2018
For the final personal project, I improved my midterm project.Besides the calculator could calculate the times for rolling of the rope, I also add two timers so that the calculator could count times in 10 seconds (countdown) or count how many times the rope rolling during how much time. In fact, they are two modes for people when use this calculator. One is timing and the other is countdown. The circuits include one Arduino Uno, one LCD screen, one trim pot and a tilt sensor. During improving the project, I added two click buttons for choosing one of two modes. For this project, after the user enters into this program, it will let the user choose one of two modes. The left mode is countdown and the right mode is timing. The program will still count 1 when the tilt sensor tilts one time and the LED light is on. In the right mode, timing, if the user stops rolling, it will wait 5 seconds and then quit. And the program will show the final time the user used and the final grade. For sure, the final time the user used will not include the 5 seconds he or she waited for. And if the user chooses the left mode, countdown, it will automatically count how many time for rolling the ropes in the restricted time and give the user the final grade eventually. The diagram is as follows.
![Final_Personal_Project_circuit](https://github.com/HarryFengwei/Final_Personal_Project/blob/master/Final_Personal_Project_circuit.PNG)
![Final_Personal_Project_diagram](https://github.com/HarryFengwei/Final_Personal_Project/blob/master/final_personal_project.jpg)
![Final_Personal_Project_diagram_2](https://github.com/HarryFengwei/Final_Personal_Project/blob/master/final_personal_project_2.jpg)
After it could work, the code is as follows.
[Final_Personal_Project_code](https://github.com/HarryFengwei/Final_Personal_Project/blob/master/LCD_Represent.ino)
(Note: The "Serial.print" and comments are for debugging and improving. And I purchased a new tilt sensor so that I do not need the debugging click button anymore.)

My purpose for this project is based on my midterm project. Besides I need to calculate the times for rolling ropes during the morning exercise, I also would like to record the time, that how long I rolled how many times. On the other side, I also want to make a plan for myself, like rolling in restricted time. It is my inspiration. For the functional part, the hardware part basically depend on my midterm project. The only thing changed on hardware is just that I added two click buttons to two digital pins. And with the program changed, the two click buttons could let the program enter into one of two modes.

And then, I would like to share the roadblocks and difficulties during the process. After I found how to add switches code for choosing mode to roll ropes, the new tilt sensor could be regarded as the first one. The new sensor is very sensible even it will sometimes count more times for once. I could not control it very accurately so that it is the first roadblock which is on hardware part. Secondly, the timing mode is easy to add a timer. However, the countdown mode is totally different from the timing mode. I should restart organizing all of the structures in countdown mode. It is like that I almost achieved to finish it, but I need to find a new way because it is not the same way. I spends much time on constructing the countdown mode. During this process, making the countdown timer and rolling counter working together is the biggest difficulty I met by now. The two elements need to be worked in one while loop. I cannot figure it out until I found that the counter and the timer should use elements instead of loops. And the last roadblock should be the countdown element. To be more specific, in this element, I need to set two new variables for save the last timing point and deduct to get the 1 second countdown. If I did not save the last statement, it will automatically countdown right after the program starts. However, I need to let the countdown mode starts right after choosing the countdown mode. This roadblock also spent much of time. Luckily, I found the way that I initialized two variables and used one of them to save the last statement to solve this problem.

Conclusively, I successfully accomplished my project. It is disappointed that Arduino could not save statistics or I did not find the way to save it. It is a pity that I did not achieve my challenging point. I will continue looking for this way on Arduino in the future and try my best to achieve this point.

And the videos below are my demo videos.
[Final_Personal_Project_video_1](https://github.com/HarryFengwei/Final_Personal_Project/blob/master/final_personal_project_video.mp4)
[Final_Personal_Project_video_2](https://github.com/HarryFengwei/Final_Personal_Project/blob/master/final_personal_project_video_2.mp4)
##### Works Cited:
http://playground.arduino.cc/Code/Stopwatch

https://www.arduino.cc/en/Tutorial/Button

https://www.arduino.cc/en/tutorial/switch

https://www.youtube.com/watch?v=Q9OhOZTY9oI

http://tutorial45.com/building-an-arduino-countdown-timer/