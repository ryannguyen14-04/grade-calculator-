# Course grade calculator

A C++ command-line program that groups scores by category and reports averages, a weighted total and a letter grade.

~~~sh
g++ -std=c++17 grade_calculator.cpp -o grades
./grades
~~~

Enter one category and score per line. Finish with a blank line.

~~~text
exam 84
final-exam 90
hw 93
lw 95
reading 88
engagement 100
~~~

Try entering a second exam score and compare the exam average. The weights reflect the original course exercise. For editable weights see my [Excel calculator](https://github.com/ryannguyen14-04/excel-grade-calculator).
