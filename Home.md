# A Better Approach To Random Number Sources on Computers

By Yuri Suchoi. Yuri works for the Total Security Assurance department of a global computer science service provider in Gomel, Belarus. His job is to develop Advanced Technologies to defend the property of corporations.

## Current Approaches and Their Problems

A major approach to generate random numbers is the Linux /dev/random device. It generates "truly" random numbers by some sort of semi-magic process which involves the use of timestamps from the arrival of network packets and other "random" events. These data points are mixed into a "pool" of random data, using a lot of estimations and guesswork.
The actual security of this approach is difficult to assess.

##
