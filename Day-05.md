19. **Finding Prime Numbers in a Range**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Number Theory  
**Description:** Write a program to find all prime numbers within a given range.  
**Example:**  
**Input:** range = [10, 30]  
**Output:** [11, 13, 17, 19, 23, 29]  
**Explanation:** Prime numbers between 10 and 30 are 11, 13, 17, 19, 23, and 29.  
***
    #include <iostream>
    using namespace std;

    bool isPrime(int num)
    {
        if (num <= 1)
        {
            return false;
        }
        else
        {
            for (int i = 2; i <= num / 2; i++)
            {
                if (num % i == 0)
                {
                    return false;
                }
            }
            return true;
        }
    }

    void prime_range(int x, int y)
    {
        for(int i=x; i <= y; i++)
        {
            if(isPrime(i))
            {
                cout<<i<<" ";
            }
        }
        cout<<endl;
    }

    int main()
    {
        int a,b;
        cout<<"Enter the range: ";
        cin>>a>>b;

        prime_range(a,b);
    }
***
20. **Checking for Perfect Numbers**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Number Theory  
**Description:** Write a program to determine if a number is a perfect number.  
**Example:**  
**Input:** number = 28  
**Output:** Perfect Number  
**Explanation:** 28 is a perfect number because its divisors (1, 2, 4, 7, 14) sum up to 28.  
***
    #include <iostream>
    using namespace std;

    int perfect_number(int num)
    {
        int sum = 0;
        for (int i = 1; i < num; i++)
        {
            if (num % i == 0)
            {
                sum = sum + i;
            }
        }
        return sum;
    }

    int main()
    {
        int number;
        cout << "Enter a number: ";
        cin >> number;

        int result = perfect_number(number);
        if (result == number)
        {
            cout << "Perfect Number" << endl;
        }
        else
        {
            cout << "Not a Perfect Number" << endl;
        }
    }
***
21. **Calculating the Sum of Even Numbers in a Range**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Mathematical Computations  
**Description:** Write a program to find the sum of all even numbers within a given range.  
**Example:**  
**Input:** range = [1, 10]  
**Output:** 30  
**Explanation:** The sum of even numbers between 1 and 10 is 2 + 4 + 6 + 8 + 10 = 30.  
***
    #include <iostream>
    using namespace std;

    int even_sum(int x, int y)
    {
        int sum = 0;
        for (int i = x; i <= y; i++)
        {
            if (i % 2 == 0)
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

        int result = even_sum(a, b);
        cout << "The sum of even numbers between " << a << " and " << b << " is: " << result << endl;
    }
***
22. **Calculating the Sum of Odd Numbers in a Range**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Mathematical Computations  
**Description:** Write a program to find the sum of all odd numbers within a given range.  
**Example:**  
**Input:** range = [1, 10]  
**Output:** 25  
**Explanation:** The sum of odd numbers between 1 and 10 is 1 + 3 + 5 + 7 + 9 = 25.  
***
    #include <iostream>
    using namespace std;

    int odd_sum(int x, int y)
    {
        int sum = 0;
        for (int i = x; i <= y; i++)
        {
            if (i % 2 != 0)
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

        int result = odd_sum(a, b);
        cout << "The sum of odd numbers between " << a << " and " << b << " is: " << result << endl;
    }
***