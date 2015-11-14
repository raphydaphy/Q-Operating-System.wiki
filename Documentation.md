**This page is currently under development and should not be used as if it were a finished file as information in it may not be correct or may be missing entirely until this message is gone**

This section contains information on the code structure of Q OS and on how to how to add code to Q OS. Because Q OS is a very new project, this page should be updated very frequently as new features are added that are relevant to developers who are working on Q OS. This page was last update to be relevant to **Q OS Pre-Alpha Update 3.2**.

## Where should code be written?

There are a number of different C files in the master branch of Q OS at the moment. Although this is subject to change at any point due to refactoring or to enable easier development, it is currently not very well defined where different parts of code should be put. In this section we will discuss each file in the Q OS master branch and what should be written into it. We will only go over .c files because there respective .h versions are only to be used to define the functions and variables that are used within the .c counterpart. The .asm, .ld and .sh files should not be modified unless new files are added or a major part of the kernel is rewritten.

### assemblyFunctions.c

Currently a very short and well defined file, assemblyFunctions.c is a file where functions should be written that require assembly-level access to the computer. The two functions currently written there, <code>inportb</code> and <code>outportb</code> are used to send and receive data from specified ports via <code>__asm__</code> to run Assembly code within the C file. These two functions are currently used only to get the current position of the cursor within the Q OS terminal or writer app.

Although unlikely, if any functions you are writing require the usage of <code>__asm__</code> then they should be written directly in assemblyFunctions.c and declared in assemblyFunctions.h.

Note: references to <code>__asm__</code> refer to the first word on [this](https://github.com/raphydaphy/Q-OS/blob/master/kernel/inc/assemblyFunctions.c#L11) file, but writing it here appears to be unsupported by markdown.

### kbDetect.c

kbDetect.c is _the_ longest file in Q OS at the moment due to a extensive <code>switch case</code> statement which should be replaced by an array lookup however I (Raph) am unsure of how to implement this. If someone else could create some code for this in a fork I'd really appreciate it, but otherwise I will try to learn about array lookups.

Anything written in kbDetect.h should have something to do with the keyboard. There is only one function there at the moment, <code>readStr()</code>. This function is used numerous times in <code>kernel.c</code> to get input from the user. It is potentially the most important function in Q OS at the moment.

An example of what is good to put in kbDetect.c would be code that should run under specific circumstances when a specific key is pressed. Although later it is planned to process keypress's in a different way, currently there is a lot of repeated code that can be modified individually for each key to have different functions for specific keys. A reason you would need to edit kbDetect.h would be, for example, if you were fixing arrow key navigation (issue #7), you would need to modify the code in kbDetect.h that runs when the left and/or right arrows are pressed. There key-codes are 75 and 77 respectively. 

### screenUtils.c

screenUtils.c is a good place to put functions that don't belong anywhere else when they don't need a whole new code file to store them in. Any functions to do with the screen, such as the already existing <code>print(string ch, int bh)</code> and a non existing function that might exist someday, <code>getLine(uint8 lineNumber)</code>, should be in screenUtils.c. 

Where the definition of what should be in screenUtils.c becomes more ambiguous is what variables should be initiated there. Currently, all variables that are required in <code>kernel.c</code> or <code>screenUtils.c</code> are currently declared in <code>screenUtils.h</code> and initialized in <code>screenUtils.c</code>. This is a bad practice and we should create a new file such as <code>kernelVariables.h</code> that can be used to declare variables in Update 4 or above.

### stringUtils.c

stringUtils.c is currently a pretty small file but is probably going to become a lot bigger soon because performing operations on strings is a really important part of programming in general and in Q OS we will need to have lots of functions that can be used to quickly perform string operations, which is the purpose of stringUtils.c. 

Any code in stringUtils should be a function, and it should have something to do with modifying strings or performing calculations on them. There are currently only two functions in the file, <code>strEql(string ch1,stringch2)</code> and <code>strlength(string ch)</code>. These have very simple purposes as they currently only are able to see if two strings have the same value and to check the length of a string respectively.

To summarize, f you are adding a new function to stringUtils.c, it should do something with strings - such as get the first x letters of a string and put the value into a second string. This file needs a lot of work currently to add functions that will let us get specific parts of a command entered in the Q Terminal, such as only letters between character 6 and character 10 and many other things.

### kernel.c

This is obviously the most important file in the Q OS master branch currently because without it there would simply be no OS. Most code should be written here if it is not a function but instead it is using functions to do things at an OS level.

The only thing that should, under almost any circumstances, **not** be written in kernel.c, are functions. There are already four different files that are described in detail above that should be contain functions and kernel.c is specifically to use the functions that already exist and not create more.