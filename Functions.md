In this section each of the functions in Q OS are described in detail so that developers of Q OS can use them without studying the source code. 

If you are writing a new function for Q OS in a forked version of the master branch, please create a subsection here that goes into detail about what your function does, how to use it and (briefly), why it works.

# strlength

This is one of the simplest functions in Q OS at the moment with the sole purpose of returning the length of the specified string. It is declared in <code>stringUtils.h</code> and initialised in <code>stringUtils.c</code>. To use the function, simply use <code>strlength(string ch)</code>, replacing <code>string ch</code> with the string you want to get the length of. For example, to get the length of a string called <code>myString</code> which must be previously declared and initialised, you can use <code>strlength(myString);</code>. To get the length of a string that you want to hard code into the output, you can for example do this: <code>strlength("This is the string that we will get the length of");</code>. There is little purpose in doing this because you can just specify the length of the string if it will always be the same, but it works nevertheless.

Because strlength returns an integer, you can use it to set any integer type variable to the length of the string you are assessing. For this usage, you will need to create or use a pre-existing integer to store the length of the string you want to evaluate and you will need to use a pre-existing string type variable to assess the length of. Assuming we want to find the length of <code>myAwesomeString</code> and store it in the integer value <code>aCoolInt</code> which does not already exist, we can simply enter this line of code: <code>uint8 aCoolInt = strlength(myAwesomeString);</code>.

The strlength function works by creating a <code>uint16</code> variable called <code>i</code> and then looping through each letter of <code>ch</code>, which is equal to the string you enter when invoking the function, until you reach the last letter of <code>ch</code>, and by that point <code>i</code> will be equal to the amount of characters in <code>ch</code>. You can see the code behind the <code>strlength</code> function in <code>/inc/stringUtils.c</code> or below:

    uint16 strlength(string ch)
    {
            uint16 i = 1;
            while(ch[i++]);  
            return --i;
    }

# strEql

The strEql is a very powerful, simple and effective function contained in <code>stringUtils.c</code> and declared in <code>stringUtils.h</code>. It is used to compare two strings and returns <code>1</code> when they are equal and <code>0</code> if they are not equal.

# clearLine

The clearLine function clears the specified line.

# updateCursor

updateCursor is used to make sure that the cursor is at the current position defined by <code>cursorX</code> and <code>cursorY</code>. All processes in Q OS have access to the <code>cursorX</code> and <code>cursorY</code> values, so they should not be overused or all the processes will cease to work due to the cursor moving at unexpected times.

# clearScreen

The clearScreen command simply loops through each line number using the clearLine command to clear all text on the screen.

# scrollUp

The scrollUp command moves the text on the screen up by the amount of lines specified in brackets.

# newLineCheck

This function just checks if the cursor is off the screen, and if it is then it executes <code>scrollUp(1)</code> to move the text up one line.

# printch

This function is used to print a single character to the screen. It has two required inputs and can be used like this: <code>printch('A',0x0F);</code>. Writing that exact code would print the letter A in white at the current position of the cursor, which you can modify by changing the values of <code>cursorX</code> and <code>cursorY</code>.

# print

The print function can be used to print any amount of characters to the screen in the colour you want. It is invoked using: <code>print("Enter some text to print to the screen",0x3A);<.code>. That example would print <code>Enter some text to print to the screen</code> at the current cursorX and cursorY position in the hexadecimal colour 0x3A. You can specify any 8-bit hex colour and also any text you want.

The <code>print</code> function theoretically supports any characters in the current Unicode character subset but some may display differently on different systems.

# readStr

Used to get input from the end user in a text based form, <code>readStr()</code> will initiate a blinking cursor and allow the user to type using an attached keyboard and receive input on the screen. <code>readStr()</code> returns a string output, so you can, for example, use: <code>string myCoolString = readStr();</code> to create a string variable called <code>myCoolString</code> that is equal to whatever the user types. 

If you set the <code>writing</code> variable to <code>1</code> before running the <code>readStr();</code> function, the enter key will have a different functionality, creating new lines instead of finishing executing the command and returning the output into the specified string if applicable. When <code>writing</code> is equal to <code>1</code>, the only way to exit the <code>readStr();</code> function is by pressing the Control key.

# inportb

This is a complex function that will return the value in a port that you specify.

# outportb

This is a assembly based function that lets you put data into a specified port.