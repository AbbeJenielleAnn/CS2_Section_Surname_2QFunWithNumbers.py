# CS2_Section_Surname_2QFunWithNumbers.py
age = int(input("Hi there! Please enter your age: "))

total = 0

for number in range(1, age + 1):
    total += number

print("The sum of all numbers from 1 to", age, "is:", total)
