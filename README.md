<h2>Red Car Counter Game</h2>

A simple computer vision game that challenges your focus using the Red Car Theory in psychology.
The goal? 
Count how many red cars pass the line. But here’s the twist—you may get distracted by other cars (blue, yellow, etc.) just like in real life when you lose focus on your goals.

<h2>The Idea</h2>

<h4>This project is inspired by the Red Car Theory:</h4>

When you focus on something (like red cars, or an opportunity), you start noticing it everywhere. Without focus, you might miss it even when it’s right in front of you.

The game blends psychology with computer vision, showing how staying focused can improve both attention and technical learning.<br><br>

<img src="https://github.com/user-attachments/assets/82c77131-b205-4a8c-80b7-c00217f14a2c"><br><br>


<h2>Technologies Used</h2>

<li>Python 3</li>

<li>OpenCV – for object detection & tracking</li>

<li>Numpy – for image/array operations</li>

<li>Tkinter / PyGame - for GUI interface</li>

<h2>How It Works</h2>

<li>Video input (or live feed) is processed with OpenCV.</li>

<li>Cars crossing a detection line are tracked.</li>

<li>A simple rule-based filter checks the car’s color.</li>

<li>If the car is red, it increments the counter.</li>

<li>GUI displays the live video feed with counters.</li>

<h2>Future Improvements</h2>

<li>Replace rule-based detection with AI models (YOLO / Haar Cascade).</li>

<li>Add multi-color counters (blue, yellow, green, etc.).</li>

<li>Add difficulty levels or gamification features.</li>

