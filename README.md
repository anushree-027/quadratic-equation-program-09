# quadratic-equation-program-09
import math

a = float(input("Enter a: "))
b = float(input("Enter b: "))
c = float(input("Enter c: "))

d = (b * b) - (4 * a * c)

if d > 0:
    x1 = (-b + math.sqrt(d)) / (2 * a)
    x2 = (-b - math.sqrt(d)) / (2 * a)
    print("Roots are real and different")
    print("x1 =", x1)
    print("x2 =", x2)

elif d == 0:
    x = -b / (2 * a)
    print("Roots are real and same")
    print("x =", x)

else:
    real = -b / (2 * a)
    imag = math.sqrt(-d) / (2 * a)
    print("Roots are imaginary")
    print("x1 =", real, "+", imag, "i")
    print("x2 =", real, "-", imag, "i")
