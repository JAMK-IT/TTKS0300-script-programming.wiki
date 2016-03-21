#31
Write a class called Student. The class should the following member variables:

- `age`
- `name`
- `student_id`

The class should have the following methods:

- `add_course()`
- `list_courses()`

`add_course()` should take the name of the course to be added and `list_courses()` should return a list of all the courses that have been added to the that instance of `Student`.

The **initializer** should take 3 parameters: `age`, `name` and `student_id`

the class should work so that the following code:

    joe = Student("Joe", 25, "f1234")
    josie = Student("Josie", 21 "f5678")

    print joe.list_courses()
    joe.add_course("script programming")
    print joe.list_courses()

    josie.add_course("network programming")
    josie.add_course("mathematics 2")

    print josie.list_courses()

produces the following output:

    []
    ['script programming']
    ['network programming', "mathematics"]

HINT: You have to define a list as a member variable of student to which you append things with `add_course()`. This list should not be passed as a parameter to `__init__`, but `__init__` should create it

#32

Use the `Student` class created in the previous assignment and create a program that reads a list of students from a file and instantiates `Student` objects based on the data in the file. The data in the file should be formatted like this:

    name;age;student_id;course1,course2,course3

In other words each line contains information for a single student separated by a semicolon (`;`). The last section contains a list of courses that the student is participating in separated by a comma (`,`).

Write a function called `read_student_data()` that takes a single parameter. The parameter should be the filename from which to read the student data. The function should read each line of the file and create an instance of `Student` based on the data in that line. After the `Student` instance is created it should be placed to a list called `students` and that list should be returned to the caller of the function.

The function should be called and the returned list should be used to print out the name and student id of each student in the list.

Here is an example `student-data.txt` file:

    joe;20;f1234;script programming,physics 1,nose picking 101
    josie;21;f5678;script programming,mathematics 2,german 1
    adam;22;f1122;mathematics 1,physics 2,german 1
    alice;22;d2233;mathematics 2,physics 2,german 2
    bob;23;d3344;mathematics 3,physics 3,algorithms and data structures

Here’s an example output from the finished program:

    joe f1234
    josie f5678
    adam f1122
    alice d2233
    bob d3344

#33

Add a function to the previous program called `filter_by_course()`. The function takes 2 parameters, the list of `Student` instances and a course name. The function then returns a list of `Student` instances that are on the course specified by the second parameter.

Call the function and print out the names and student IDs of each student on the list returned by `filter_by_course()`

Here’s a program to demonstrate the usage of `filter_by_course()`

    students = read_student_data("student_data.txt")
    math2_students = filter_by_course(students, "mathematics 2")

    # print names and ids of each student in the math2_students list
    # you will have to do this part yourself ;)

And here’s the example output with the example file provided in the previous assignment:

    josie f5678
    alice d2233

HINT: use filter() inside the filter_by_course() function!