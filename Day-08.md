35. **Finding the Sum of Prime Numbers in a Range**  
**Difficulty:** Medium  
**Topics:** Number Theory, Mathematical Computations  
**Description:** Write a program to calculate the sum of all prime numbers within a given range.  
**Example:**  
**Input:** range = [1, 10]  
**Output:** 17  
**Explanation:** The sum of prime numbers between 1 and 10 is 2 + 3 + 5 + 7 = 17.  
***
    #include <iostream>
    using namespace std;

    bool isPrime(int num)
    {
        int count = 0;
        if (num <= 1)
        {
            return false;
        }
        else
        {
            for (int i = 1; i <= num; i++)
            {
                if (num % i == 0)
                {
                    count++;
                }
            }
        }

        if (count != 2)
        {
            return false;
        }
        else
        {
            return true;
        }
    }

    int sum_ofPrime(int x, int y)
    {
        int sum = 0;
        for (int i = x; i <= y; i++)
        {
            if (isPrime(i))
            {
                sum = sum + i;
            }
        }
        return sum;
    }

    int main()
    {
        int a, b;
        cout << "Enter the range: ";
        cin >> a >> b;

        int sum = sum_ofPrime(a, b);
        cout << "The sum of prime numbers between " << a << " and " << b << " is: " << sum << endl;

        return 0;
    }
***
36. **Finding the N-th Triangular Number**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Mathematical Computations  
**Description:** Write a program to find the N-th triangular number.  
**Example:**  
**Input:** N = 4  
**Output:** 10  
**Explanation:** The 4th triangular number is 10 (sum of the first 4 natural numbers).  
***
    #include <iostream>
    using namespace std;

    int triangular_number(int num)
    {
        int result = ((num) * (num + 1)) / 2;
        return result;
    }

    int main()
    {
        int n;
        cout << "Enter a number: ";
        cin >> n;

        int result = triangular_number(n);
        cout << "The " << n << " triangular number is: " << result << endl;

        return 0;
    }
***
37. **Checking for Perfect Squares**  
**Difficulty:** Easy  
**Topics:** Mathematical Computations  
**Description:** Write a program to determine if a number is a perfect square.  
**Example:**  
**Input:** number = 16  
**Output:** True  
**Explanation:** 16 is a perfect square (4^2 = 16).  
***
    #include <iostream>
    #include <cmath>
    using namespace std;

    int main()
    {
        int num;
        cout << "Enter a number: ";
        cin >> num;

        int result = sqrt(num);
        if (result * result == num)
        {
            cout << num << " is a Perfect square" << endl;
        }
        else
        {
            cout << num << " is not a Perfect square" << endl;
        }
    }
***
38. **Finding the Sum of Squares of Digits**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Mathematical Computations  
**Description:** Write a program to find the sum of the squares of the digits of a number.  
**Example:**  
**Input:** number = 123  
**Output:** 14  
**Explanation:** The sum of the squares of digits is 1^2 + 2^2 + 3^2 = 14.  
***
    #include <iostream>
    using namespace std;
    #define ITER 10

    int sum_ofSquares(int num)
    {
        int count = 0;
        int digit, sum = 0;
        for (int i = 0; i <= ITER; i++)
        {
            if (num / 10 != 0)
            {
                count++;
            }
        }

        for (int i = 0; i <= count; i++)
        {
            digit = num % 10;
            sum = sum + (digit * digit);
            num = num / 10;
        }
        return sum;
    }

    int main()
    {
        int number;
        cout << "Enter a number: ";
        cin >> number;

        int result = sum_ofSquares(number);
        cout << "The sum of squares of digits of " << number << " is: " << result << endl;

        return 0;
    }
***
39. **Generating a Square Matrix of a Given Size**  
**Difficulty:** Medium  
**Topics:** Arrays, Matrix Operations  
**Description:** Write a program to generate a square matrix of a given size and fill it with sequential numbers.  
**Example:**  
**Input:** size = 3  
**Output:**  

1 2 3    
4 5 6    
7 8 9    
**Explanation:** A 3x3 matrix is generated with sequential numbers.   
***
    #include <iostream>
    using namespace std;

    void generate_pattern(int x)
    {
        int count = 1;
        for (int i = 0; i < x; i++)
        {
            for (int j = 0; j < x; j++)
            {
                cout << count << " ";
                count++;
            }
            cout << endl;
        }
    }

    int main()
    {
        int size;
        cout << "Enter size of a side: ";
        cin >> size;

        generate_pattern(size);

        return 0;
    }
***
40. **Calculating the Sum of Digits of a Number Until Single Digit**  
**Difficulty:** Medium  
**Topics:** Mathematical Computations  
**Description:** Write a program to keep summing the digits of a number until a single digit is obtained.  
**Example:**  
**Input:** number = 9875  
**Output:** 2  
**Explanation:** The sum of digits is 9 + 8 + 7 + 5 = 29, and then 2 + 9 = 11, and finally 1 + 1 = 2.  
***
    #include <iostream>
    using namespace std;

    int count_digits(int n)
    {
        int count = 0;
        while (n != 0)
        {
            n = n / 10;
            count++;
        }
        return count;
    }

    int sum_untilSingle(int x)
    {
        int sum, digit;
        while (count_digits(x) > 1)
        {
            sum = 0;
            while (x != 0)
            {
                digit = x % 10;
                sum = sum + digit;
                x = x / 10;
            }
            x = sum;
        }

        return x;
    }

    int main()
    {
        int num;
        cout << "Enter a number: ";
        cin >> num;

        int result = sum_untilSingle(num);
        cout << "The sum of digits is: " << result << endl;

        return 0;
    }
***
41. **Finding the Count of Specific Digits in a Number**  
**Difficulty:** Easy  
**Topics:** Basic Programming, String Manipulation  
**Description:** Write a program to count the occurrences of a specific digit in a number.  
**Example:**  
**Input:** number = 122333, digit = 3  
**Output:** 3  
**Explanation:** The digit 3 occurs 3 times in the number 122333.  
***
    #include <iostream>
    using namespace std;

    int digit_occurence(int num, int dig)
    {
        int count = 0, digit;
        while (num != 0)
        {
            digit = num % 10;
            if (digit == dig)
            {
                count++;
            }
            num = num / 10;
        }
        return count;
    }

    int main()
    {
        int number, digit;
        cout << "Enter number and digit to be searched: ";
        cin >> number >> digit;

        int result = digit_occurence(number, digit);
        cout << "The digit " << digit << " occurs " << result << " times in the number " << number << endl;

        return 0;
    }
***
42. **Generating a Fibonacci Sequence Using Recursion**  
**Difficulty:** Medium  
**Topics:** Recursion, Sequences  
**Description:** Write a recursive program to generate the Fibonacci sequence up to a given number.  
**Example:**  
**Input:** number = 5  
**Output:** 0, 1, 1, 2, 3  
**Explanation:** The Fibonacci sequence up to 5 is generated.  
***
    #include <iostream>
    using namespace std;

    int fibonacci(int n)
    {
        if (n == 0)
            return 0;
        if (n == 1)
            return 1;
        return fibonacci(n - 1) + fibonacci(n - 2);
    }

    void fibonacci_usingRecursion(int num)
    {
        for (int i = 0; i < num; i++)
        {
            cout << fibonacci(i) << " ";
        }
    }

    int main()
    {
        int number;
        cout << "Enter a number: ";
        cin >> number;

        fibonacci_usingRecursion(number);

        return 0;
    }
***
43. **Finding All Divisors of a Number**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Mathematical Computations  
**Description:** Write a program to find all divisors of a given number.  
**Example:**  
**Input:** number = 12  
**Output:** 1, 2, 3, 4, 6, 12  
**Explanation:** The divisors of 12 are 1, 2, 3, 4, 6, and 12.  
***
    #include <iostream>
    using namespace std;

    void divisors(int num)
    {
        for (int i = 1; i <= num; i++)
        {
            if (num % i == 0)
            {
                cout << i << " ";
            }
        }
    }

    int main()
    {
        int number;
        cout << "Enter a number: ";
        cin >> number;

        divisors(number);

        return 0;
    }
***