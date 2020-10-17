Welcome to the Errata_Tutorials_CodeExercises wiki!

***

This is a repository provided for students to develop and practice their coding skills. The first assignments are in MATLAB but they progress into other languages including Simulink, Python, C/C++ - as well as specific deployments such as databases.

# Code Challenge #1 - Local Line Fitting

For the first code challenge, your goal is to modify the code given at our repo: [ivsg-psu/PathPlanning_GeomTools_SlopeInterceptFromNPoints](https://github.com/ivsg-psu/PathPlanning_GeomTools_SlopeInterceptFromNPoints/wiki), which perform a line fit of data. 

Your first task is to study this code (and the style), learn how it works, and then create your own repository in GitHub to start working on this as a project. We want you to become very familiar with repository management, access, and code sharing. Further, we want new programmers to see good practices on commenting, code organization, and function usage.

Once this is complete, write a NEW function: fcn_geometry_find_slope_intercept_from_local_N_points. Your function should allow the user to input an integer start_index (say 24) and a number of points M (say 17), and the function will then give the slope/intercept from point 24 out to a total of 17 points, so that it is doing a LOCAL line fit, not global fitting. In other words, if someone gives you data that has 20,000 points and we only want a line fit around point 223 using only this point and the 16 points thereafter (for a total of 17 points), we would call this function as follows to get the slope and intercept:

       start_index = 226;
       M = 17;
       [slope,intercept] = fcn_geometry_find_slope_intercept_from_local_N_points(data,start_index,M);

Once this code working, a good idea is to create some test cases - just like you see me do in the script that is attached - that show the results of the line fitting, even in situations that may "break" the code. Make sure to choose complicated situations as we'll be using your code for the next code challenge which is going to be more difficult. One suggestion is to using lots of plotting of your resulting line fits on top of your data to show how these line fits change as you move through the data.

# Code Challenge #2 - Paths into Lines
Now that the above code is working, the next goal is use this code to spot locations of local line fits of a path. In other words, if a path is being followed, and the path consists of line segments that are sampled with noise, your goal is to find the underlying line segments that correspond to each point - e.g. to convert the noisy data into line segments. There are several ways to solve this: clustering, Allen Variance, RANSAC, Hough transforms, etc. Feel free to pick your favorite method!

<img src="https://github.com/ivsg-psu/Errata_Tutorials_CodeExercises/blob/main/Challenge_02_PathsIntoLines/PathsIntoLines.jpg" height="400" width="400" >


