# Python-control-flow
Learning Python conditions, loops and decision-making. 

# Repository 2: Python Control Flow

print("STUDENT GRADE CHECKER")

student_name = input("Enter student name: ")
marks = float(input("Enter marks out of 100: "))

if marks >= 80:
    grade = "A"
elif marks >= 70:
    grade = "B"
elif marks >= 60:
    grade = "C"
elif marks >= 50:
    grade = "D"
else:
    grade = "F"

print("Student:", student_name)
print("Grade:", grade)
