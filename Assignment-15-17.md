# 15.

Write a Python script that contains:

- A list countrycodes containing strings ("fi", "se", "no")
- A dict codemap that has "fi", "se" and "no" as keys and the names of those countries as values (finland, sweden and norway)
- Another dict, countries, that contains the country names (finland, sweden and norway) as keys. The value should be a dict with two items:
 - “head honcho” as the key and a tuple with the country’s prime minister’s name and age as a value
 - “population” as the key and a the population of the country as a float.  

Make sure you got the syntax correct by printing out countrycodes, codemap and countries.

To save you from googling that stuff here is the required information:

- Finland
 - population: 5.439 million
 - Prime minister: Juha Sipila, 54 years old
- Sweden
 - Population: 9.593 million
 - Prime minister: Stefan Lofven, 58 years old
- Norway
 - Population: 5.084 million
 - Prime minister: Erna Solberg, 54 years old

Note: Normally we would use objects to store this kind of information but we haven’t covered them yet and this assignment is about lists, tuples and dicts.

**Omit the umlauts (ä, ö, å etc.)**

# 16.

Take that values from the previous assignment and write a Python script that iterates the countrycodes list, uses the codemap dict to get the key name for the country in question and print the information from the countries dict formatted like this:

    finland:
        head honcho: Juha Sipila, who is 54 years old
        population: 5.439000 million
    sweden:
        head honcho: Stefan Lofven, who is 58 years old
        population: 9.593000 million
    norway:
        head honcho: Erna Solberg, who is 54 years old
        population: 5.084000 million

Use \n and ‘\t’ to format the output.

**Omit the umlauts**

**Note:** the printing must be done using iteration (for) and dict lookups(x[y] syntax), manually printing each value will not count as a correct answer

# 17.

Rearrange the code from previous exercises:

- Make a folder called "moduuliharkka"
 - Make a python file called "country_data" where you put the lists and dicts from the exercise 15.
- Then make a new folder inside the moduuliharkka-folder called "funktio" (tip: __init__)
 - Put the code from exercise 16. inside a function and save it as a .py file in the funktio-folder
- Go back to your moduuliharkka-folder, make a main.py file where you import the country_data module and the funktio folder as a package
- Call the function imported in the main.py script

**Note:** Return just your .py files  
**Note2:** Your previous exercises don't need to work perfectly for this one, importing modules and packages is the important part here