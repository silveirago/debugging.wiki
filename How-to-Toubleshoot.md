## Troubleshooting / Finding the Problem

### Start Using the Codes in This Folder
Test your buttons and potentiometers to see if they are working correctly. They should have a steady response, like HIGH/LOW for buttons and 0-1023 for potentiometers. If they are not working fine with these examples, there might be a problem in your circuit.

### Your Code is Not Compiling
In the IDE, try to read the dialogue box (the black box below the IDE) to understand what the problem is. Sometimes it might seem confusing, but it can give you a good idea of what the issue could be.

- Did you choose the right board?
- Did you choose the right USB port?
- Have you downloaded and installed all libraries correctly?

If you have done everything right so far and still can't find any error, be humble. It's not because you have read your code 10 times that it means you read it correctly. Do not underestimate your tiredness! Take the time to read the code again. Often, it is a different letter that was written, or a missing semicolon (`;`). Search, rest, and search again.

### Your Code Compiles, But You Do Not Know Where the Problem Is
First, be humble. Do not blame the Arduino, the board, or the computer. The problem is (98% chance) you. In this case, the ideal is to first debug the circuit. You MUST have a multimeter. Use the multimeter to check the continuity of your circuit. First, check the continuity of all the GNDs, 5Vs, and each component. If you find a lack of continuity somewhere, redo the soldering or rearrange the jumpers. If the problem continues, you may have a faulty component.

### You Checked Your Circuit and You're Sure It's All Right
Debugging the code is more complicated; there is no exact recipe. It requires reading the code line by line to find the possible problem. Often your algorithm is wrong, meaning you are not giving the correct instructions to the Arduino, something is in the wrong order, etc.

In this case, use the serial monitor extensively! Try printing what's coming out of various parts of your code, one at a time. Sometimes you think it should be outputting "10-100", but it's outputting "-2". Why? Then, you'll have to do a mental gymnastics to find out. It can be difficult, but for me, it's one of the nicest parts of the process.

A good practice is to put on paper every task your Arduino is performing and try to simulate the expected outputs, do the calculations, do the "IFs" and see what actually comes out.

### It Still Does Not Work, and You're in Doubt
Take a step back. If you used a multiplexer and it is not working with your code, try using the library example. If it still does not work, it's because your system has problems. Using the native Arduino and library examples is a better way to test the problem in your circuit or code. If it works there, the problem is your code. If it does not work, the problem is in your circuit!

### The Potentiometer, or Any Other Analog Sensor, is Sending a Signal When It Should Not
Every potentiometer has an unstable nature. We try to solve this in the code by setting a minimum value that must be changed for an event to happen. In general, this minimum is stored in the variable `varThreshold`. Increase its value and see if it improves.
