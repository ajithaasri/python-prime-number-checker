# python-prime-number-checker
# taking input from user
number = int(input("Enter any number: "))

# prime number is always greater than 1
if number > 1:
    for i in range(2, number):
        if number % i == 0:
            print(number, "is not a prime number")
            break
    else:
        print(number, "is a prime number")
else:
    # if the entered number is less than or equal to 1
    print(number, "is not a prime number")

INPUT & OUTPUT:

Enter any number: 7
7 is a prime number
