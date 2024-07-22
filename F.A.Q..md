### Troubleshooting

**Q: When I move a pot, the minimum value is 1 or more, or the maximum is 126 or less.**

**A:** To fix this issue, look for the `potMin` and `potMax` variables in the code. Use "Command + F" on a Mac or "Ctrl + F" on Windows to search for these variables. 

- Increase `potMin` if your pot is not reaching 0.
- Decrease `potMax` if it's not reaching 127.

---

**Q: ERROR: MIDI not Declared.**

**A:** Did you add the MIDI library? If yes, follow these steps:

Look for: //MIDI_CREATE_DEFAULT_INSTANCE();
Check the comment status:
- If the line starts with //, remove the //.
- If the line does not start with //, add // at the beginning.
