This document is a working draft to specify the requirements for the configuration file format. The functionality should contain at least the most commonly-used operations that DMDX supports but it should also deprecate unnecessary features and obsolete parameters.

# Mapping from item files
See the original specification at http://psy1.psych.arizona.edu/~jforster/dmdx/help/dmdxhitemfiles.htm

## Parameter line

The original DMASTER apparently only allowed a single character to designate parameters, but DMDX added the ability to use keywords, which were surrounded by angle brackets to distinguish them, _e.g._ `<scramble 8>`

 - <del>NITM [n]: number of items in file</del>

   Not needed because this can be calculated automatically. 

 - MDSP [m]: method of display

 - DEL [d]: number of ticks delay between pressing the foot switch and presentation of that item
   
   The new configuration should not use the notion of "ticks" at all, rather replacing it with a defined unit of time, such as "ms" or "s" or a parseable time string based on seconds. As far as the foot switch goes, this is a tabled question concerning the role of the foot pedal in general. Hopefully it will be possible to use a USB foot pedal just like any other input and that will be accessible through the keyboard events in JavaScript.

 - <del>FD [f]: frame duration. This controls the normal duration of a frame in clock ticks.</del>

   Because of the reliance on actual time instead of ticks, this is not needed.

 - TIME LIMIT [t]: time limit for a correct response (in msec)

 - BLOCKSIZE [s]: size of a block for item-scrambling

 - GROUPING [g]: number of items to be grouped together for scrambling

 - SEED [i]: initial seed for the random number generator for scrambling

## Instructions to subject

## Items

 - [CR]: correct response indicator

   Could be one of four values to indicate what the "correct" response is:

   - `+` "truthy" values such as "yes," "same," "true," "grammatical," etc…
   - `-` "falsey" values such as "no," "different," "false," "ungrammatical," etc…
   - `^` no response is expected
   - `=` either truthy or falsey responses are considered correct

 - [ITMID]: item number

   Item number collisions are resolved by using the last item of the given number in the item file. If it's `0` it's an "instruction" to the test subject. The item numbers for practice items are independent of the real items in the file, meaning that they can safely overlap.

## Practice items

## Experimental items

## Termination line (end-of-experiment message)