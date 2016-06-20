

# Encoder Interface

Ultimately, we want to have the position of each encoder stored non-volatile, so the axis position is known at power up. This means, for each axis, we need quadrature decoding, up down counter and a way to communicate the axis position to the step generator. 

Here is a sketch for [reading quadrature on the attiny85](https://thewanderingengineer.com/2013/05/05/rotary-encoder-with-the-attiny85/)

And, another for [using i2C on the attiny](http://playground.arduino.cc/Code/USIi2c). 

[A guide to programming the ATTiny. ](http://highlowtech.org/?p=1229)