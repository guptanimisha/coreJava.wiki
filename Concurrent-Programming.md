**Needs**
* Reduced programmer effort
* Increased performance
* Better maintainability
* Increased reliability

**Executor**
1. For larger applications
2. For separating thread management and creation.
3. Facilitates the standardised invocation, scheduling and execution of threads.

_Executor Interface_
* The interface provides a way of decoupling task submission from the mechanism of how each task will run, including details of thread use, scheduling etc.
* An Executor is normally used instead of explicitly creating threads.

_ExecutorService Interface_
-> extends Executor interface
* Has features that help manage the lifecycle of both the individual tasks and executor itself.

**Executors**
It is a factory for creating various kinds of ExecutorService implementations.

```
class RunnableThread implements Runnable {
  RunnableThread() {
    System.out.println("Child Thread");
  }
  
  public void run() {
    System.out.println("Hi I'm new thread");
  }
}

public class MainCall {
  // calling thread call using executors 
  ExecutorService service = Executors.newSingleThreadExecutor();
  service.execute(new RunnableThread());
}
```

**Callables and Futures**
* There was no provision for callable thread to return values to the calling thread.
* With the addition of Callable<V> interface it was made possible.
* Class Thread has to implement Callable interface.
* Similarity: Both are designed to be used where there are classes whose instances are potentially executed by another thread.

* Callable thread implements call() method the way as we implement the run() method when Runnable interface is used.
* call() method return the required date to the calling thread.
* Calling thread uses the submit() method on ExecutorService instance instead of execute() method.
* submit() method submits callable object for execution and returns a Future object. Calling thread can then call the get() method on the Future object to retrieve the result set by the callable thread.

- If the result is ready, it will be returned.
  If not, the calling thread will be blocked.