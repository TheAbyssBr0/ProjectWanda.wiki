# Python prototype
The python prototype so far has three main stages for which performance has to be evaluated.
* input and processing
* finding locations of interest
* output

A consistent bench-marking scheme is to be developed. I am considering a real script of an entire film. The target words can remain the same as what has been provided by the client. 

## Possible avenues of improvement 
* For input processing the targets can be put into a forest data-structure with close to constant-time random access. 
* For finding locations of interest the words can be iterated through linearly, comparing each word with targets stored in the forest. If the word does not produce a match midway through it can be skipped.
* For storing the locations of interest, a bit-mask of length number-of-characters can be used instead of storing all the indexes as integers in a vector.
* For output processing, instead of printing out one character at a time, it could print out contiguous non-highlighted parts at a time.

## Benchmark
The bee movie script is to be used. It has a total of more than 50 000 characters and possibly bigger than anything this program will be used for. I don't see why this would be worse than anything else to evaluate the performance of the prototype.

## Performance evaluations
### Timing the whole prototype. Will it run?  
It runs! No less than 1.6 real seconds to run the whole thing on my machine. 

### Prototype good enough?
I'd say it is. But this isn't about delivering a product as much it is about practising to code well and there are many ways this can be improved! 

### Timing the 3 different stages. 
```
Sample data from a real test run

Time required for input and processing: 0.0013942718505859375s
Time required for main processing: 0.01159214973449707s
Time required for output: 1.6240501403808594s
```
Turns out calling the print function 50 000 times has its penalties in performance, with more than 99% of the runtime being used for the output alone. This is what I will focus on improving first as it will benefit the run time the most.

### What's next? 

"So what can we looking forward to next?" I hear nobody say because nobody is ever gonna read this. I'll answer anyway for the sake of my sanity.
1. A full version 1.0 release in python.

Before I move everything to a different programming language, I want to try and optimise the program on python. See how far I can push it. I can then have a point of comparison with python for everything else I come up with afterwards. 

2. A full version 2.0 release in C.

Frankly, I could use a lot more practice in C. That is the only real reason. The ironic part is, if I was getting paid I wouldn't get to this point.
