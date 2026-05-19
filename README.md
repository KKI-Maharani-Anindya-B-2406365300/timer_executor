# Tutorial 1: Timer

## Experiment 1.2: Understanding how it works
**Result:**
When running the program, the text "hey hey" is printed to the console *before* "howdy!". 

**Explanation:**
This happens because 'spawner.spawn' simply adds the asynchronous task to the executor's queue; it does not pause or block the main thread. The main thread continues running synchronously and immediately executes the 'println!("... hey hey")' statement. The tasks sitting in the queue only begin executing when 'executor.run()' is finally called at the very end of the script.

![alt text](image.png)