# Game Programming 1 - Lab 1

## Student ID: **2535641**

### Question(s)

Please take a look at the attached PDF and source folder.

### Answer(s)

**Step1:** B (right-click)

**Step 5:** 

 **Question 01:** The initial stablity of the asteroid is equal to it's size (which is 64 pixels), as observed in the code snippet from the asteroid class below:

``` java
stability = size;
```

**Therefore, the stability is 64.**

**Qestion 02:** The stability decreases by *damage* which has an initial value of 16, as observed in the following code snipet from the bullet class:
``` java
private int damage = 16;
```
And here is the one for reducing the stability:
``` java
stability = stability - damage;
```