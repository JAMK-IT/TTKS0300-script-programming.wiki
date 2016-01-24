# Assignments - Deadline 1.2.

7. Make a function called "compare" which takes two parameters, compares them and returns the greater number

combare(10,20)
>> 20

		def compare(x,y):
			if x > y:
				return x
			else:
				return y

8. Make a function which takes 

9. Make a function called "sumDivisibleByTwo" which takes two parameters, sums them up and checks if the sum is divisible by 2. If it is print "Yes it is!" and if not "Nope."

(tip: %)

		def dic(x,y):
			sum = x+y
			if sum%2 == 0:
				print "True"
			else:
				print "False"

10. Create a function, called sum, that takes a list of numbers as a parameter and it returns the sum of the numbers in the list. So when given the list [1,2,3,4,5] the function should return 15, list [1,1,1,1] should return 4 etc.

11. Write a function, called largest, that is given a list of numbers and the function returns the largest number in the list.

12. Write a function, called reverse, that is given a list and it returns the list in reverse order.

The function should work like this:

print reverse([1,2,3,4]) # prints [4,3,2,1]
print reverse(["aa", "bb", "cc"]) # prints ["cc", "bb", "aa"]

Hint: pop

Note: Using reverse from the standard library is not allowed

13. Write a function called sum2 that takes a number and sums all the numbers starting from 0 up to that number.

print sum2(3) # prints: 6
print sum2(12) # prints: 66

14. Write a function vowels that is a given a string and it returns the number of vowels in that string. To keep things simple, do not include ö, ä and å.

print vowels("aaa") # prints: 3
print vowels("aba") # prints: 2
print vowels("bca") # prints: 1

15. This assignment might be a bit complicated, but give it a try!

Write a function called symbols that takes a string containing +, = and letters. The function should return True if all of the letters in the string are surrounded by a + symbol. In other words:

print symbols("++++")       # prints: True
print symbols("====")       # prints: True
print symbols("+=+=")       # prints: True
print symbols("++++=++++=") # prints: True
print symbols("a")          # prints: False, 'a' is not surrounded by + symbols at all!
print symbols("a+")         # prints: False, 'a' is surrounded by + only on the left side!
print symbols("+a")         # prints: False, 'a' is surrounded by + only on the right side!
print symbols("+a+")        # prints: True
print symbols("+a+====+b+") # prints: True
print symbols("+a+==x==+b+") # prints: False, 'x' is not surrounded by + symbols at all