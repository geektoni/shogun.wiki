# Parameters' Observers (Developer guide)

## Summary

We wanted to add to Shogun the ability of observing classes' member variables and to record their value. This is a handy feature because it would permit to users to get more fine-grained information about what is going on inside specific algorithms. For instance, one would like to observe how the weights of a LARS algorithm change over the training phase. 

We also added the possibility, for some type of data, to serialize the measurement to a Tensorflow event file. These file can then be used with Tensorboard to do data visualization. 

## Implementation

### Observed value's structure

Since Shogun's classes contain many variables of many different types, we needed a structure capable of wrapping different types. The class `ObservedValue` was developed to satisfy this need. Information are sent to observers by means of this class. It consists of different information:
* Name of the parameter it contains;
* Type of the parameter it contains (this data is useful only with respect to observers);
* An `Any` object which store the actual value in a type-agnostic way;
* A `step` variable which store a numerical "index" (it is used for data visualization with Tensorboard);

### Parameters' observers

To analyze the data contained into the `ObservedValue` instanced, a series of parameter's observers were built.
The base class is `ParameterObserverInterface`, which contains the virtual methods needed by an observer. The most important are:
* `on_next()`: this is the main method that needs to be implemented in all the observers subclasses. Here the actual analysis of the `ObservedValue` happens;  

### SGObject