# PU Lesson 4 Creating Packages

## Practice 1. Declaring user-defined exceptions in a package

Create a package named `my_exceptions`. Declare two user-defined exceptions, `e_eat_too_much` and `e_work_too_much`, and associate them with error codes `-20000` and `-20010`, respectively. The package only declares exceptions, so it is a bodiless package and does not require a package body.

## Practice 2. Creating package procedures

Create a package named `my_life` with two public procedures, `eat()` and `work()`. When called, `eat()` raises an error with code `-20000`, and `work()` raises an error with code `-20010`. Choose your own error messages.

## Practice 3. Calling package procedures and handling exceptions

Write an anonymous block that calls `eat()` and then `work()` from the `my_life` package. Use the user-defined exception names from Practice 1 to catch the corresponding exceptions and print their error messages. Keep both procedure calls in executable sections, outside the exception-handling sections.

## Practice 4. Declaring and using a package cursor

1. Create a package specification for `dept_pkg`.
2. In the package specification, declare a `RECORD` type and choose its name. Include four fields named `employee_id`, `first_name`, `last_name`, and `dept_name`.
3. In the package specification, declare a cursor with a name of your choice and use the `RECORD` type you declared as its return type.
   - The cursor retrieves each employee's ID, first name, last name, and department name (`dept_name`).
4. Create the package body for `dept_pkg` and define the cursor's query in the body.
5. Write an anonymous block that uses the package cursor to print each employee's ID, first name, and department name (`dept_name`).

Here is an excerpt from the sample output.

```
...
105 David IT
106 Valli IT
107 Diana IT
108 Nancy Finance
109 Daniel Finance
110 John Finance
111 Ismael Finance
112 Jose Manuel Finance
113 Luis Finance
114 Den Purchasing
115 Alexander Purchasing
116 Shelli Purchasing
117 Sigal Purchasing
118 Guy Purchasing
119 Karen Purchasing
...
```

## Practice 5. Public and private procedures and functions in a package

Add the public function `employee_count(p_department_id IN NUMBER) RETURN NUMBER` to `dept_pkg`. It returns the number of employees in the specified department. If the department does not exist, return `NULL`.

Have `employee_count` call the private function `validate_department(p_department_id) RETURN BOOLEAN` to check whether the specified department exists. The private function returns `FALSE` if the department does not exist and `TRUE` if it does.

Use a `SELECT` statement to produce a report with the following columns.

- Department ID (`department_id`)
- Department name (`department_name`)
- Employee count (`employee_count`), calculated by calling the `employee_count` function
