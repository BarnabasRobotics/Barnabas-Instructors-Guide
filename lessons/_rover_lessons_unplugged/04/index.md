---
layout: lesson
title: Lesson 4 &middot; Breadboarding, Resistance and Parallel Circuits
suggested_time: 50-60 min
videos:
    - link: https://youtu.be/lLRY2_0TJZA
      text: Breadboarding, Resistance, Parallel Circuits
---

### What You'll Need

Before we start, make sure that you have everything that you need for this lesson.

- 1 x 300-pin breadboard
- 2 x Arduino Jumper Wires (Pin-Pin)
- 2 x AA Battery Holders (Socket connectors)
- 2 x AA Batteries
- 5 x 3V LEDs
- 2 x 470 Ohm resistors
- 2 x 4.7K Ohm resistors

### Overview

In this lesson we will continue our exploration of circuits and learn about:

- Breadboarding
- Parallel Circuits
- Resistance


### Full Tutorial Video

{% include youtube.html id='lLRY2_0TJZA' %}

### Bonus Activity: Going Further With Resistance

You may have noticed the two different types of resistor that we have are differentiated based on the colors of their bands. As it turns out we can tell the exact strength of a resistor based on the color of those bands.

<img src="rtable.png" alt="resistor_table" style="zoom:70%;" class="image right" />

Let’s walk through this chart together. In the Numeric Value column we see that each color is given a number value associated with it. These numbers are only applied to the first two colored bands on a resistor. Those two numbers are combined into one 2 digit number. For example our 4,700 Ohm resistor has the colors yellow and violet as it’s first two color bands, in that order. From this we know that resistor’s value must start with the number 47, which we know it does. The third band on the resistor is the multiplier. We take the number denoted by the color of that band (in this case 100-red) and multiply that number and the 2 digit number from earlier together (47x100), giving us 4,700 Ohms. 


The fourth band on a resistor is what’s called it’s tolerance. Tolerance is the error that one can expect in the resistor. For example, a gold tolerance band on our 4,700 Ohm resistor tells us that it may not be exactly 4,700 Ohms, but we can expect it to be within 5% of that. So the resistor could be as small as 4,465 Ohms or as big as 4,935 Ohms. The last column in the table above is labelled Temperature Coefficient. We don’t need to worry about what that means, as it is only used in resistors with five bands or more.

{% include badge.html type="activity" content="Have the students come up with the color code for a resistor that has a strength of your choosing. If you would like, you can put the students in groups and give each group a different resistor value to work on." %}

### Bonus Activity: Going Even Further With Resistance

With knowledge of Ohm’s law, we can calculate the current going through the circuit when either resistor is used. Ohm’s law (V=IR) can be rewritten as I=V/R \\(\frac{\Delta{V}}{R}\\). Both the voltage and the resistance are known to us so we can calculate current in both cases.

   * I=5/470 -> I=0.01 Amps (Amperes are the unit used to measure current)
   * I=5/4700 -> I=0.001 Amps

{% include badge.html type="tidbit" content="Not all resistors are 'Ohmic' resistors, as in ones that follow Ohm's laws. An Ohmic resistor always has the same resistance, where as a non Ohmic resistor has a fluctuating resistance based on some parameter. For example if you were to measure the resistance of a light bulb while it is off, you would measure a fairly low resistance. But if you turned the lightbulb on, the resistance would skyrocket due to how much hotter the lightbulb became. If non Ohmic resistors are used in simple circuits such as this one, some interesting effects can be created." %}

{% include badge.html type="best_practice" content="Do not dismantle the circuits at the end of this lesson. We will be building on these circuits for the rest of the project and it would be convenient if we did not have to start from scratch! Just make sure to unplug your battery before putting the circuits away." %}