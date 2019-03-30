## Concept
### Thread
Thread is the smallest schedulable unit in the computer system; Threads share the same memory space, so the inter-thread communication is super easy. So state synchronization is at the heart of multi-thread programming. 

**Writing correct concurrent programs is primarily about managing access to shared, mutable state.**

## Synchronization
Always use the proper synchronization whenever data is shared across threads. Synchronization techniques in Java includes: the keyword synchronized, volatile, atomicity etc.

## Java Memory Model
The Java Memory Model requires fetch and store operations to be atomic, but for nonvolatile long and double variables, **the JVM is permitted to treat a 64-bit(long or double) read or write as two separate 32-bit operations.**

## Volatile Variables
When a field is declared volatile, the compiler and runtime are put on notice that this variable is shared and that operations on it should not be reordered with other memory operations. Volatile variables are not cached in registers or in caches where they are hidden from other processors, so a read of a volatile variable always returns the most recent write by any thread.
 * Volatile variables can only guarantee visibility.
 * Not strong enough to provide atomicity.
 

## Lock
Locking is not just about mutual exclusion; it is also about memory visibility.

### Thread Safety
A piece of code is called thread safe means the code will always behave correctly when accessed from multi-threads, without additional synchronization or coordination on the part of the calling code, regardless the scheduling or interleaving of he execution of those threads by the runtime environments.
One of technique to achieve thread safety without synchronization is thread confinement, make the variable only accessible to a single thread, e.g. local variable, thread local variables.

Local variables are intrinsically confined to the executing thread; they exist on the executing thread's stack, which is not accessible to other threads.
Thread-Local provides get and set accessor methods that maintain a separate copy of the value for each thread that uses it, so a get returns the most recent value passed to set from the currently executing thread.
Conceptually, you can think of a ThreadLocal<T> as holding a Map<Thread,T>

### Intrinsic Lock

Each object has a built-in intrinsic lock. The intrinsic lock is reentrant. The fact that every object has a built-in lock is just a convenience so that you needn't explicitly create lock objects.