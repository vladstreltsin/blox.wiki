[I am going to start writing general thoughts and explanations about the Blox project without any order. When I have enough content I'll give it some structure]

# What is Blox
To put it simply, I started Blox because I wanted to have some tool like MATLAB's Simulink in python. Over time I began noticing that many of the programs that I write are best described by block diagrams. Really, when I needed to explain how some algorithm works I always started by saying "well, we have this box here that does this-and-that and this box feeds some other box that does something, and so on...". This 'blocky' description is quite natural and gets to capture the main ideas of the provided solution. What it does best is to precisely define the interfaces the different blocks share (via so-called 'ports') and basically create a nice loosely-coupled design.  However, when it comes to implementing this block diagram I always found myself in need of refactoring it with some class hierarchy that may in fact lose this 'low coupling' property since, in general, class interactions are not so well defined in the Object-Oriented Paradigm. 
The natural question that I asked myself was whether I can program with block diagrams directly? If so, how can I represent them best using classes? How can their structure be manipulated? How can I define their execution schemes? 
There are some really nice frameworks that implement this idea, namely: Simulink, Ptolomy II. 
[Maybe I can give a short review about each?]

