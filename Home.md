# Debugging Guide

This repository contains various code examples and tests for troubleshooting and debugging hardware circuits and Arduino projects.

## Getting Started

1. **Clone the Repository**
   ```bash
   git clone https://github.com/silveirago/debugging.git
   cd debugging
   ```

2. **Install Required Libraries**
   Ensure you have all the necessary libraries installed. You can find the required libraries in the respective folders.

3. **Testing Hardware Components**
   - **Buttons and Potentiometers:** Use the provided test codes to check if buttons and potentiometers are functioning correctly. They should give steady responses (HIGH/LOW for buttons and 0-1023 for potentiometers).
   - **Circuit Continuity:** Use a multimeter to check the continuity of GNDs, 5Vs, and each component.

4. **Code Compilation Issues**
   - Check if the correct board and USB port are selected in the Arduino IDE.
   - Ensure all libraries are installed correctly.
   - Read the error messages in the IDE's dialogue box carefully for clues.

5. **Debugging Circuits**
   - Use a multimeter to verify the continuity of the circuit.
   - Ensure all solder joints and connections are secure.
   - Test individual components if a specific part is not working.

6. **Debugging Code**
   - Use the Serial Monitor to print values from different parts of the code to identify where it might be going wrong.
   - Verify the logic and order of operations in your algorithm.

7. **Handling Sensor Noise**
   - Adjust the threshold value in the code to filter out noise from analog sensors like potentiometers.
