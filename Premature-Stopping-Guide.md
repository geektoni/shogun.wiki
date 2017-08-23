# Premature Stopping (Developer guide)

## Summary

Premature stopping feature enable us to write algorithms that can be stopped prematurely and yet obtain some meaningful result from the computation that has been done. This is meant to be a small guide to summarize what this feature consist of and how it is implemented, so that developers can have a better insight on what was done and how.

## Implementation

At the present moment, this feature is implemented only for `CMachine` derived classes, which means that only algorithms which inherit from `CMachine` will be able to benefit from the premature stopping feature.
Here I will show some code snippets (taken directly from `Machine.h`) which show which methods and member variables were added.

### Member variables
First of all, there are some member variables which are used to manage everything:
* `std::atomic<bool> m_cancel_computation`: atomic flag which is used to signal when an algorithm need to be prematurely stopped;
* `std::atomic<bool> m_pause_computation_flag`: atomic flag which is used to signal when an algorithm needs to be paused;
* `std::condition_variable m_pause_computation`: conditional variable used to make threads wait;
* `std::mutex mutex`: used to pause thread when dealing with multithreaded environments;

### Methods
There are then three methods which can be used to manage these variables and implement the stopping/pausing/resuming behavior of algorithms. These method are pretty self-explicative and their usage is quite the same for all possible implementations, for these reason a macro was defined to simply developer's life. If one want to simply add to its method premature stopping capabilities, it just need to add this macro on top of his loop statements. 
```c++
SG_FORCED_INLINE bool cancel_computation() const;
SG_FORCED_INLINE void pause_computation();
SG_FORCED_INLINE void resume_computation();

#define COMPUTATION_CONTROLLERS\
	if (cancel_computation())\
		continue;\
	pause_computation();
```