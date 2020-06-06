# Python prototype
The python prototype so far has three main stages for which performance has to be evaluated.
* input and processing
* finding locations of interest
* output

A consistent bench-marking scheme is to be developed. I am considering a real script of an entire film. The target words can remain the same as what has been provided by the client. 

## Possible avenues of improvement 
* For input processing the targets can be put into a forest data-structure with close to constant-time random access. 
* For finding locations of interest the words can be iterated through linearly, comparing each word with targets stored in the forest. If the word does not produce a match midway through it can be skipped.
* For storing the locations of interest, an array of boolean of length number-of-characters can be used instead of storing all the indexes as integers in a vector.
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

"So what can we look forward to next?" I hear nobody say because nobody is ever gonna read this. I'll answer anyway for the sake of my sanity.
1. A full version 1.0 release in python.

Before I move everything to a different programming language, I want to try and optimise the program on python. See how far I can push it. I can then have a point of comparison with python for everything else I come up with afterwards. 

2. A full version 2.0 release in C.

Frankly, I could use a lot more practice in C. That is the only real reason. The ironic part is, if I was getting paid I wouldn't get to this point.

# Update: 5th June
I don't mention the year because I expected to be done with this project in the span of the year

## Boolean array vs vector of target words. Is the boolean array the answer I was hoping for?
Turns out it isn't. A vector of targets would only use the same amount of memory as an array of boolean if there is at least 1 target word every 32 characters. That is quite dense. Ignoring memory limitations, The vector is also better for runtime of the output portion of the whole program and as the printing as of now takes more than 99% of the entire runtime, I should focus on providing improvements to it.  

### So how is the performance better, exactly?
The vector can determine the amount of the string that would need to be printed before highlighting in constant time. A boolean array would have to have a linear search.

### And how are you getting both position and length of a target word in a 4 byte int?
The right-most 3 bytes will be used for position and the last byte on the left will be used to store the length of the word.

### Interesting side-effects?
Nope. Quite boring. The program will only be able to process over 16 million character-long inputs with targets that are no greater than 255 characters long each. While not incredibly huge numbers, they are sufficient.
### Just use struts you fool!
No :disappointed:  
Make me :angry:  
  
Bad joke aside, a 3-byte position seems to be the perfect sweet-spot where it isn't too short (like a short, which true to it's name would be too short). I don't want to go through the trouble of implementing completely new 3 byte data storage that might not even work completely well with the extra byte that remembers the length. As of now, I believe the best way to do this is to have them together within one 4-byte integer.