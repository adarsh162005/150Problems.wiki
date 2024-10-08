1. Determining Even/Odd Numbers
Difficulty: Easy
Topics: Basic Programming
Description: Write a program to check whether a number is even or odd.
Example:
Input: number = 4
Output: Even
Explanation: Since 4 is divisible by 2, it is an even number.
***
    #include <iostream>
    using namespace std;

    int main()
    {
        int num;
        cout << "Enter a Number: ";
        cin >> num;
        if (num % 2 == 0)
        {
            cout << "Even" << endl;
        }
        else
        {
            cout << "Odd" << endl;
        }
    }
***
2. Checking for Prime Numbers
Difficulty: Easy
Topics: Basic Programming, Number Theory
Description: Write a program to determine if a number is prime.
Example:
Input: number = 7
Output: Prime
Explanation: 7 has no divisors other than 1 and itself, so it is a prime number.
***
    #include <iostream>
    using namespace std;

    int main()
    {
        int prime;
        int count = 0;
        cout << "Enter a Number: ";
        cin >> prime;

        if (prime < -1)
        {
            cout << "Not a Prime Number" << endl;
        }
        else
        {
            for (int i = 1; i <= prime; i++)
            {
                if (prime % i == 0)
                {
                    count++;
                }
            }

            if (count > 2)
            {
                cout << "Not a Prime Number" << endl;
            }
            else
            {
                cout << "Prime Number" << endl;
            }
        }
    }
***
3. Validating Leap Years
Difficulty: Easy
Topics: Basic Programming, Date Handling
Description: Write a program to check if a given year is a leap year.
Example:
Input: year = 2020
Output: Leap Year
Explanation: 2020 is divisible by 4 but not by 100, or it is divisible by 400, so it is a leap year.
***
    #include <iostream>
    using namespace std;

    int main()
    {
        int year;
        cout << "Enter Year: ";
        cin >> year;

        if (year % 400 == 0)
        {
            cout << "Leap Year" << endl;
        }
        else if (year % 100 == 0)
        {
            cout << "Not a Leap Year" << endl;
        }
        else if (year % 4 == 0)
        {
            cout << "Leap Year" << endl;
        }
        else
        {
            cout << "Not a Leap Year" << endl;
        }
    }
***