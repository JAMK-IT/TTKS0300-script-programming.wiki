# 23

Write a function `speeding_ticket` that is given the speed of a car and the speed limit. The function should return a tuple that contains information about the amount of the fine and whether or not the driver loses his license. If the car’s speed exceeds the speed limit by 5 km/h the driver receives a fine of 100€ and if the car’s speed exceeds the speed limit by 20km/h he gets a fine of 500€ and loses his license.

The returned tuple should contain the amount of the fine as the first value and a boolean informing whether or not the driver lost his license (`True` loses license, `False` does not).

    print speeding_ticket(50, 50) # No fine. prints: (0, False)
    print speeding_ticket(60, 50) # 100€ fine, doesn't lose license. Prints: (100, False)
    print speeding_ticket(100, 50) # 500€ fine, loses license. Prints: (500, True)

# 24

Write a function called `calculator` that takes 3 parameters:

- a string which can be either “add”, “sub” or “multiply”
- Number
- Another number

when the string is…

- “add”, the two numbers are added together and the result is returned from the function.
- “sub”, the two numbers are subtracted and the result is returned from the function
- “multiply” the two numbers are multiplied and the result is returned from the function.

In other words, the function should work like this:

    print calculator("add", 1, 2) # should print 3
    print calculator("sub", 1, 2) # should print -1
    print calculator("multiply", 1, 2) # should print 2