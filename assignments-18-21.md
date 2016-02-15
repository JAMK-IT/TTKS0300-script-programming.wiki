# 18

Write a function called 'division' which takes two parameters and divides the first parameter with the second. Write an exception handler and make the program to tell the user if there is a ZeroDivisionError. Otherwise it should return the division of the parameters.

# 19

Update your function so that when the user calls the function with wrong type as a parameter it says "One or both of your parameters are wrong type!" (Don't remove the ZeroDivision exception!)

# 20

Make an exception which tries your new function and tells the user if he/she had wrong amount of parameters

# 21

Make Error handling for following errors and test them with small scripts:

- NameError
- IndexError
- KeyError

# 22

This function adds an element to a list inside a dict of lists. Rewrite it to use a try-except statement which handles a possible KeyError if the list with the name provided doesn’t exist in the dictionary yet, instead of checking beforehand whether it does. Include `else` and `finally` clauses in your try-except block:

    thedict = [] # You can use existing dict as well

    # function takes a dict, a list name and the element
    def add_to_list_in_dict(thedict, listname, elements):
        if listname in thedict:
            l = thedict[listname]
            print("%s already has %d elements." % (listname, len(l)))
        else:
            thedict[listname] = []
            print("Created %s." % listname)
            thedict[listname].append(elements)
            print("Added %s to %s." % (elements, listname))

    thedict[listname].append(element)
    print("Added %s to %s." % (element, listname))