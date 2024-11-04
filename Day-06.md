23. **Finding the Fibonacci Number at a Specific Position**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Sequences  
**Description:** Write a program to find the Fibonacci number at a specific position.  
**Example:**  
**Input:** position = 5   
**Output:** 5  
**Explanation:** The Fibonacci number at position 5 is 5 (sequence: 0, 1, 1, 2, 3, 5).  
***
    #include <iostream>
    using namespace std;

    int fibonacci_atPosition()
    {
        int F1 = 0, F2 = 1, F3, pos;
        cout << "Enter position: ";
        cin >> pos;

        if (pos == 1)
        {
            return F1;
        }
        else if (pos == 2)
        {
            return F2;
        }
        else
        {
            for (int i = 2; i <= pos; i++)
            {
                F3 = F1 + F2;
                F1 = F2;
                F2 = F3;
            }
            return F3;
        }
    }

    int main()
    {
        int result = fibonacci_atPosition();
        cout << result << endl;
    }
***
24. **Printing Prime Numbers Less Than a Given Number**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Number Theory  
**Description:** Write a program to print all prime numbers less than a given number.  
**Example:**  
**Input:** number = 20  
**Output:** 2, 3, 5, 7, 11, 13, 17, 19  
**Explanation:** The prime numbers less than 20 are 2, 3, 5, 7, 11, 13, 17, and 19.  
***
    #include <iostream>
    using namespace std;

    bool isPrime(int n)
    {
        if (n <= 1)
        {
            return false;
        }
        else
        {
            for (int i = 2; i <= n / 2; i++)
            {
                if (n % i == 0)
                {
                    return false;
                }
            }
            return true;
        }
    }

    void lessThan_prime(int x)
    {
        for (int i = 1; i <= x; i++)
        {
            if (isPrime(i))
            {
                cout << i << " ";
            }
        }
        cout << endl;
    }

    int main()
    {
        int num;
        cout << "Enter a number: ";
        cin >> num;

        lessThan_prime(num);
    }
***
25. **Finding the Number of Digits in a Number**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Mathematical Computations  
**Description:** Write a program to count the number of digits in a given number.  
**Example:**  
**Input:** number = 12345  
**Output:** 5  
**Explanation:** The number 12345 has 5 digits.  
***
    #include <iostream>
    using namespace std;

    int digits(int x)
    {
        int count = 1;
        while (x != 0)
        {
            if (x / 10 != 0)
            {
                count++;
            }
            x = x / 10;
        }
        return count;
    }

    int main()
    {
        int number;
        cout << "Enter a number: ";
        cin >> number;

        int result = digits(number);
        cout << "No of digits in " << number << " are: " << result << endl;
    }
***
26. **Checking if a Number is a Narcissistic Number**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Number Theory  
**Description:** Write a program to check if a number is a narcissistic number (where the sum of its digits raised to the power of the number of digits  equals the number itself).  
**Example:**  
**Input:** number = 153  
**Output:** Narcissistic Number  
**Explanation:** 153 is a narcissistic number because 1^3 + 5^3 + 3^3 = 153.  
***
    #include <iostream>
    #include <cmath>
    using namespace std;

    int digits(int x)
    {
        int count = 1;
        while (x != 0)
        {
            if (x / 10 != 0)
            {
                count++;
            }
            x = x / 10;
        }
        return count;
    }

    int narcissistic(int x, int y)
    {
        int digit, sum = 0;
        int temp = x;
        for (int i = 0; i < y; i++)
        {
            digit = temp % 10;
            sum = sum + pow(digit, y);
            temp = temp / 10;
        }
        return sum;
    }

    int main()
    {
        int number;
        cout << "Enter a number: ";
        cin >> number;

        int no_of_digits = digits(number);
        int narcissistic_number = narcissistic(number, no_of_digits);

        if (number == narcissistic_number)
        {
            cout << "Narcissistic Number" << endl;
        }
        else
        {
            cout << "Not a Narcissistic Number" << endl;
        }
    }
***
27. **Generating a Pattern of Numbers**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Patterns  
**Description:** Write a program to generate number patterns (e.g., sequential numbers in a matrix).  
**Example:**  
**Input:** rows = 3  
**Output:**  

   1    
   2 3    
   4 5 6  
***
    #include <iostream>
    using namespace std;

    void pattern_rows(int x)
    {
        int num = 1;
        for (int i = 1; i <= x; i++)
        {
            for (int j = 1; j <= i; j++)
            {
                cout << num << " ";
                num++;
            }
            cout << endl;
        }
    }

    int main()
    {
        int rows;
        cout << "Enter no of rows: ";
        cin >> rows;

        pattern_rows(rows);
    }
***
28. **Finding the Sum of the Digits of the Factorial of a Number**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Mathematical Computations  
**Description:** Write a program to find the sum of the digits of the factorial of a given number.  
**Example:**  
**Input:** number = 4  
**Output:** 6  
**Explanation:** The factorial of 4 is 24, and the sum of the digits (2 + 4) is 6.  
***
    #include <iostream>
    using namespace std;

    int factorial(int x)
    {
        int fact = 1;
        for (int i = x; i > 0; i--)
        {
            fact = fact * i;
        }
        return fact;
    }

    int sum_of_digits(int y)
    {
        int digit, sum = 0;
        int temp = y;
        while (temp != 0)
        {
            digit = temp % 10;
            sum = sum + digit;
            temp = temp / 10;
        }
        return sum;
    }

    int main()
    {
        int number;
        cout << "Enter a number: ";
        cin >> number;

        int fact = factorial(number);
        int result = sum_of_digits(fact);
        cout << "The factorial of " << number << " is " << fact << " and sum of digits of factorial is " << result << endl;
    }
***