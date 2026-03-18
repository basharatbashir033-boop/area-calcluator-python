#write  a program to create an AREA CALCULATOR

print("=== Area Calculator ===")
print("""press 1 to get the area of  Circle
press 2 to get the area of Rectangle
press 3 to get the area of square""")

choice = int(input("Enter your choice (1-3): "))

if choice == 1:
    radius = float(input("Enter the radius of circle: "))
    area = 3.14 * radius * radius
    print("Area of Circle =", area)

elif choice == 2:
    length = float(input("Enter the length of rectangle: "))
    width = float(input("Enter the width of rectangle: "))
    area = length * width
    print("Area of Rectangle =", area)

elif choice == 3:
    side = float(input("Enter the the side: "))
    area = side**2
    print("Area of square=", area)

else:
    print("Invalid input choice")
