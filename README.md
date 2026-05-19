# Tutorial 1: Timer

## Experiment 1.2: Understanding how it works
**Result:**
When running the program, the text "hey hey" is printed to the console *before* "howdy!". 

**Explanation:**
This happens because 'spawner.spawn' simply adds the asynchronous task to the executor's queue; it does not pause or block the main thread. The main thread continues running synchronously and immediately executes the 'println!("... hey hey")' statement. The tasks sitting in the queue only begin executing when 'executor.run()' is finally called at the very end of the script.

![alt text](image.png)

## Experiment 1.3: Multiple Spawn and removing drop

**Result:**
The program successfully queues and runs multiple asynchronous tasks concurrently. However, after finishing all tasks, the program hangs and never terminates.

**Explanation:**
1. **Multiple Spawn:** When we spawn multiple tasks, they are all sent to the executor's queue. Because they are asynchronous, the executor can poll them concurrently. They all yield at the same time during the 2-second sleep, and wake up together to print their "done" messages.
2. **Removing Drop:** The executor runs a loop (`while let Ok(task) = self.ready_queue.recv()`) that continuously listens for new tasks. This loop only ends when the communication channel is closed. The channel only closes when all senders (`spawner`) are destroyed. By removing `drop(spawner)`, the sender remains alive in the `main` function, so the executor waits indefinitely for more tasks that will never arrive. 

![alt text](image-1.png)