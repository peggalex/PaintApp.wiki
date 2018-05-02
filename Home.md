Welcome to the PaintApp wiki!

This project is an extension of a school project I worked on with 3 other classmates. It didn't turn out how I would have liked, as it was super unorganized and the underlying GUI was kind of ugly - so I thought I would try to recreate the architecture from ground up. However, this was really tiresome and took ages (I heavily underestimated the complexity of implementing the java CardLayout component as an MVC). This is the result of about 2 weeks work on it on my own during the summer. This wiki will be interspersed with screenshots from my project facebook group to provide context.

### Old (unappealing IMO) GUI:
![Old GUI was ugly in my opinion](https://i.imgur.com/Qm6nWD9.png)

# Features
Tools are selected in the tool box. Most are shapes or lines that can be drawn with pretty intuitive functionality. Of note, polylines can be suspended with a double click, and the select tool supports pressing shift to select multiple shapes - as well as deleting shapes by selecting a shape and pressing backspace. Outline color and fill color can be changed, where fill color has the option of being transparent. However, the hit detection for selecting a transparent shape is the same as if the shape was filled. 

I am most proud of the fill tool.

### My revamped GUI:
![My GUI](https://i.imgur.com/h4O9qr9.png)

# The Fill tool
I spent the most time during the project working on the fill tool. The algorithm has evolved significantly over time, but the fundamental logic behind has been pretty consistent. The way the algorithm works is it takes the color of the spot that was clicked. It then recursively searches adjacent pixels to see if they are the same color. If they are, keep recursively calling. If they are not, stop this recursive branch - the break condition. To prevent infinite loops of checking a pixel previously checked, we have a collection of previously viewed points that we check as well (this is further optimised by also holding the previous point in a variable). 

The original algorithm was a recursive function that stored all the pixels and then painted all the pixels one by one. This algorithm worked on very small shapes, but even a moderately sized shape on a computer screen can span hundreds of thousands of pixels - ie a 500x500 pixel shape has 250 000 points in it. This caused stack overflow a lot on my machine. Changing it from a recursive function to a while loop with a deque ADT got rid of the stack overflow, but large shapes would take minutes to render. 

### Old algorithm would take almost 100 seconds for even small shapes
![Old algorithm would take almost 100 seconds for even small shapes](https://i.imgur.com/f9y2TNT.png)

Thinking back to complexity of different data types, I knew that if I initialized a 2D array with the width and height of the whole screen, it would be a lot slower than the best case of a 1 dimensional ArrayList (the best case being only a single element in the ArrayList, compared to the height x width amount of space allocated for the 2D array). However, this 2D array has constant run-time to access elements. If I made a 2D boolean array of the Y and X coordinates of different pixels, I could just set the boolean to be true iff I've searched it already. Now, every branch of the recursive function would not have to iterate through an ArrayList of hundreds of thousands of elements to see if the point has already been checked, it would just access the 2D array with the coordinates immediately. The run time difference of this implementation verses the ArrayList was night and day. Whereas it would take hundreds of seconds before, it was now instantaneous. However, it was still laggy when creating multiple fills, as there were thousands of dots being individually painted every paintComponent(). 

### The difference between the arraylist implementation and the 2D array was night and day
![The difference between the arraylist implementation and the 2D array was night and day](https://i.imgur.com/VLNZIPd.png)
![The difference between the arraylist implementation and the 2D array was night and day 2](https://i.imgur.com/clQOm3J.jpg)

The final optimization was to move from an implementation where each dot was painted individually, to a rectangle painted with an image. The imageis altered so the colors in the fill section were painted in the desired color, and all the other space was colored with an alpha of 0. The size of the image is minimized to the smallest rectangle possible that can fit all the points (without rotation). It's pretty fast now, and I am quite pleased of the result of hours of development and thinking. I only figured out this solution outside of the class, as the project was time sensitive. 