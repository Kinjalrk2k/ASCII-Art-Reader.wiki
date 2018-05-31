# Step 1:
### Grab an ASCII art!

First of all, you need to find an ASCII art. Search the web or make an ASCII art yourself. Note: the ASCII art should be purely in text form(alphabets, numbers and special characters). No Unicode characters are allowed here.

Save your art in a text file lets say art.txt

# Step 2:
### Include the .cpp file!

You must be using this menu in your programs, so make sure that you put the menu_creator.cpp in your working directory.

Then you can just use the following statement

````c++
#include "ascii_art.cpp"
````

If you intend to use this file from a static location or from a variable directory(within your working directory), then do include that path, so that your program can use the code within ascii_art.cpp

# Step 3:
### Verify ascii_art.cpp file once again!

Open the ascii_art.cpp file in your editor and verify that the main() function in menu_creator.cpp is either deleted or commented out. If not, then the main() function would conflict with the main() function in your program and ultimately return an error

**Warning: The main function in ascii_art.cpp was intended for representative purposes, so you don't need that part of the code in your program!**

# Step 4:
### Identify your initial printing location!
A crucial step. You have to identify the location at which your art should be printed.

*Think of the console window as a graph paper.

Follow the diagram given in the ascii_art.cpp(also presented below:)
````c++
/*	NOTE: x and y position elements are based on the coordinate system
		It looks like as if the whole program is in the 4th quadrant
		(0,0)	x(1)	x(2)	x(3)	.	.	.
		y(1)
		y(2)
		y(3)
		.
		.
		.
	*/
````
Every program in C++ actually executes in the fouth quadrant of the coodinate system(Note, but the ordinate is always taken as positive). The horizontal is the x axis and the vertical is the y axis, as you can see in the above diagram. The first point of the program(where the program execution starts is (0,0), which is the top-left corner.

Look into the following diagram for more information
![The Axes ](https://user-images.githubusercontent.com/34955854/40572437-ffceb30a-60c9-11e8-8d6f-6653e0c9c969.png)

Hence, if you want to view your menu on a position 5 on the X-axis and 3 on the Y-Axis, then your coordinates are (5,3)

*Note: The first line in the X-axis and Y-Axis is each noted as zero i.e, the abscissa = 0 and the ordinate = 0, respectively. Thus, a position of (5,0) means that it's on the X-Axis(Horizontally, the first line) and (0,3) means that it's on the Y-Axis(vertically, the first line).

# Step 5:
### Use the function!
To use the function, use the following command
````c++
ascii_art("art.txt", x, y);
````
Here art.txt should be replaced with the name of the file, you have used to store the ASCII art(with the full directory, if not in the root directory of the program)

x and y are integer variables denoting the starting position of printing the art, which you figured out in the previous step.

if you want to print the art at (5,3), use it like this:
````c++
ascii_art("art.txt", 5, 3);
````

On the other hand, if you want to print the art from the origin (0,0), ignore the x and y arguments:
````c++
ascii_art("art.txt");
````

# Voila! You are done! :ok_hand: