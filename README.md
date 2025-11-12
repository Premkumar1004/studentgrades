# studentgrades
students = []
n = int(input("Enter number of students: "))

for i in range(n):
    print(f"\nEnter details for student {i+1}:")
    name = input("Name: ").strip()
    roll_no = input("Roll Number: ").strip()
    grade = float(input("Grade (0–100): "))

    student = (name, roll_no, grade)

    students.append(student)


print("\n--- Student Details ---")
for s in students:
    name, roll_no, grade = s
    print(f"Name: {name}, Roll No: {roll_no}, Grade: {grade}")

grades = [s[2] for s in students]
average = sum(grades) / len(grades)
print(f"\nClass Average Grade: {average:.2f}")

print("\n--- Pass/Fail List ---")
for s in students:
    status = "Pass" if s[2] >= 50 else "Fail"
    print(f"{s[0]} ({s[1]}) - {status}")
