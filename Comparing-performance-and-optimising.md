# The benchmark

The full bee movie script is used as the input file and the targets used were provided by the client. Three distinct phases are timed.
1. The processing time for putting the targets into a suitable data structure
2. The time taken to find all target words in the input text
3. The time taken to print out the input with targets highlighted

# Python prototype

The python prototype (main.py) pushes all the target words onto a python list and then for each of target words, it uses python's find function to check if the target word is in the text. The find function stops when the target is first found. The index of the target is noted and then the rest of the input (found index:end of input) is put into the find function until it no longer finds a match and returns an index of -1. The coordinates (index and length of word) of the found highlight words are appended as a tuple to a list.

The prototype then goes through the input and painstakingly prints out the input letter-by-letter. This is a huge bottleneck.

While phase 1 quite quick due to just using python's split function, phase 2 runs in O(n*m) time complexity where n and m are input length and number of target words respectively. Phase 3 runs in O(p) time where p is the number of characters in the input.

### 'Benchmarking' the prototype
```
Time required for input and processing: 5.8042999626195524e-05s
Time required for main processing: 0.01181718899988482s
Time required for output: 1.7065671959999236s
```

# Optimisation strategy
Phase 3 takes more than 99% of the runtime of the script and so this is where the focus should be.

The plan is to put the single word targets into a python set and the multi word targets into a python dictionary with the first word of the target as a key (because what 2nd year computer science student doesn't love using hash tables?). The input is then checked word-by-word and the set and dictionary are checked for if these words exist in them. The coordinates would look the same as the prototype except they would be sorted in ascending order which should help phase 3 tremendously.

The time complexity for phase 1 should be unchanged. Phase 2 should have a time complexity of O(n) where n is the length of input. Phase 3 should have a time complexity of O(q) where q is the number of words to be highlighted.

### Benchmarking v0.5(app.py) which does implements the optimisation strategy in python
```
Time required for input and processing: 0.00042205399950034916s
Time required for main processing: 0.020225667999511643s
Time required for output: 0.024061201000222354s
```

# Thoughts on the results of v0.5 benchmarks

I am not going to lie even though the prototype was insanely inefficient, I was quite happy when I saw greater than 30x performance uplift of v0.5. This was until I noticed that phase 2 was taking almost twice as long to complete. My theory is that a lot of the logic in v0.5 is handled by the python script whereas for the prototype it was handled by python's built-in functions which are implemented in C. (I discovered the real reason for the performance deficit a few lines down the way.)

# Frankensteining the prototype and v0.5

Just use the Python's sort function on the coordinates and port over (more like copy over) the phase 3 of v0.5. And the results are...
```
Time required for input and processing: 6.47450005999417e-05s
Time required for main processing: 0.011913837000065541s
Time required for output: 0.005385100000239618s
```
About 2x as fast as v0.5! Even with the disadvantage in Big-O! 

## HOW?! WHAT'S GOING ON HERE?!
Anyone else see the huge difference in printing time?  
Turns out the frankenstein build/prototype build was not having as great luck at finding highlighted words as app.py!
```
Targets found by app.py: 9675
Targets found by main.py and frankenstein.py: 658
``` 
No wonder it's faster! Well I guess I sure showed whoever wrote main.py (who happens to be the same individual as myself).  
  
Well, you know what they say! No point in being faster if you're not correct.