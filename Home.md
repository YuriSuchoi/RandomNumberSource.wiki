# A Better Approach To Random Number Sources on Computers

By Yuri Suchoi. Yuri works for the Total Security Assurance department of a global computer science service provider in Gomel, Belarus. His job is to develop Advanced Technologies to defend the intellectual property of corporations worldwide.

## Current Approaches and Their Problems

A major approach to generate random numbers is the Linux /dev/random device. It generates "truly" random numbers by some sort of semi-magic process which involves the use of timestamps from the arrival of network packets and other "random" events. These data points are mixed into a "pool" of random data, using a lot of estimations and guesswork.
The actual security of this approach is difficult to assess.

Also, the bandwidth of this method is in the range of a dozens of bits per second at best.

## A Better Approach

As always in computer security, the KISS (Keep It Simple And Stupid) approach is the best one. This is because the more simple a procedure is, the easier it can be understood and analyzed by human reviewers:

1.) The computer (which might actually be a very small embedded microcontroller) is loaded with 256 bits of Physical Randomness during production, or during a user-initiated installation phase. The random data is best generated from a Noise Diode and an amplifier. Any bias can be removed by sampling more than 256 bits and applying and accumulating and encrypting with a non-secret key and a strong cipher like AES or GOST
