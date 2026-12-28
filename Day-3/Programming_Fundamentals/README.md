IBM – Programming Fundamentals

- Variables
- Data types
- Input and output
- Basic programming concepts

print("IBM - Day 3")

name = input("Enter name: ")
m1 = int(input("Enter mark 1: "))
m2 = int(input("Enter mark 2: "))
m3 = int(input("Enter mark 3: "))

total = m1 + m2 + m3
avg = total / 3

print("Name:", name)
print("Total:", total)
print("Average:", avg)

if avg >= 50:
    print("Pass")
else:
    print("Fail")
