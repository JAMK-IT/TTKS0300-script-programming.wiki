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

# 25

Add a `"divide"` operation to your calculator from the previous assignment and make sure it can handle division by zero(use `try` and `except`). If a division by zero occurs return `None`.

What happens when you try to divide 5⁄2? Try to come up with a reason why the result is a bit off.

**Note:** Returning `None` like this is usually not the correct choice, but in this case it is done for simplicity.

# 26

Extend the function in the previous assignment to handle `TypeError` which is caused when you try to divide a number with a non-number (e.g. character).

# 27

Write a Python script that generates and prints a pseudo random number between 0 and 10 using the standard library’s `random` module’s `randint` function. You can find the documentation for the `random` module [here](https://docs.python.org/2/library/random.html) (you want to read about randint, you can glance at the other stuff too if you want)

# 28

Write a Python script that generates a random number between 0 and 20 (0 and 20 are included in the range) and asks the user to guess the number.

Requirements:

- The program should ask the number 5 times. If the user guesses correctly the program should print “correct!” and exit.
- If the user doesn’t guess correctly after 5 times the program should print “game over, you lost! the correct number was ??” and exit.
- The game should display a how many times the user has guessed and how many tries he has left
- If the user inputs a number that is less than 0 or bigger than 20, the game should print an error message and let the user guess again (number of remaining guesses shouldn’t change)
- If the user inputs a non-number, the program should print an error and let the user try again (number of remaining guesses shouldn’t change)

Example output:

    ++ Guessing Game ++  
    Guess a number between 0 and 20 !  
    Guess 1/5: a  
    Not a number, try again  
    Guess 1/5: 999  
    The guess should be between 0 and 20, try again  
    Guess 1/5: -1000  
    The guess should be between 0 and 20, try again  
    Guess 1/5: 10  
    sorry, try again!  
    Guess 2/5: 5  
    sorry, try again!  
    Guess 3/5: 4  
    sorry, try again!  
    Guess 4/5: 11  
    sorry, try again!  
    Guess 5/5: 12  
    sorry, try again!  
    game over, you lost! the correct number was 9  

# 29

Write a Python script that mimics the `cat` UNIX tool. `cat` reads a given file and prints it’s content to **stdout**. In other words, you have to write an application that reads a filename **from the command line arguments (sys.argv list)**. So if you execute the application from the **command line** (`cmd` on Windows) like this:

`python assignment29.py test.txt`

contents of test.txt get printed out if the file exists. And if you execute the application like this:

`python assignment29.py test2.txt`

Contents of the file `test2.txt` get printed out.

Note that both `test.txt` and `test2.txt` have to be in the same folder as `assignment29.py`.

The whole point with these command line arguments is that you can print out different files **without changing the Python code**

Optional:

- If no command line arguments are given the program should print an error “not enough arguments”. Hint: sys.argv is a list (remember len())
- If the file is not found or it cannot be read the exception should be handled and an error message should be printed (the relevant exception is IOError)

Example output:

    $ python assignment29.py players.txt
    Lee Sedol
    Park Junghwan
    Xie He
    Chen Yaoye
    Tan Xiao
    Iyama Yuta
    Piao Wenyao
    Gu Li
    Kong Jie
    Jian Weijie
    Zhou Ruiyan
    Ida Atsushi