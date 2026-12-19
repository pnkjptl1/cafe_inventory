**What did you predict for Warmup.java, and what did it actually print? Explain the lines that surprised you.**

I was surprised that casting 130 to a byte resulted in -126 because the byte range is -128 to 127



**What is the difference between the static variable totalProducts and the instance variable name?**

Static variable totalProducts belongs to the class and is shared by all Products objects and instance variable name  belongs to the specific object and each object has it's own copy of this variable



**What does the copy constructor do, and why does changing p2.name not change p1.name?**

A copy constructor creates a new object by copying the field values of an existing object. Changing p2.name does not affect p1.name because p1 and p2 refer to two separate objects, each having its own instance variables. Since String is immutable, assigning a new name to p2.name does not modify the original String referenced by p1.name.



**Why does Java force you to write (int) average when converting a double to an int, and what happens to the decimal part?**



Java requires explicit casting when converting a double to an int because it is a narrowing conversion that may result in data loss. The fractional part is discarded without rounding, and only the integer part is retained

