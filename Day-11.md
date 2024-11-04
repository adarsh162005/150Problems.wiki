10. **Finding the Number of Perfect Numbers Up to a Given Limit**  
**Difficulty:** Medium  
**Topics:** Number Theory  
**Description:** Write a program to find how many perfect numbers exist up to a given limit.  
**Example:**  
**Input:** limit = 30  
**Output:** 1  
**Explanation:** There is only one perfect number (6) up to 30.  
***
    #include <iostream>
    using namespace std;

    int perfectNo_limit(int lim)
    {
        int count = 0;
        for (int i = 1; i <= lim; i++)
        {
            int sum = 0;
            for (int j = 1; j < i; j++)
            {
                if (i % j == 0)
                {
                    sum = sum + j;
                }
            }
            if (sum == i)
            {
                count++;
            }
        }
        return count;
    }

    int main()
    {
        int limit;
        cout << "Enter the limit: ";
        cin >> limit;

        if (limit <= 0)
        {
            cout<<"Enter valid limit!"<<endl;
            return -1;
        }

        int perfect_nos = perfectNo_limit(limit);
        if (perfect_nos == 1)
        {
            cout << "There is only one perfect number up to " << limit << endl;
        }
        else if (perfect_nos > 1)
        {
            cout << "There are " << perfect_nos << " perfect numbers up to " << limit << endl;
        }

        return 0;
    }
***
11. **Finding the Largest Prime Factor of a Number**  
**Difficulty:** Medium  
**Topics:** Number Theory  
**Description:** Write a program to find the largest prime factor of a given number.  
**Example:**  
**Input:** number = 28  
**Output:** 7  
**Explanation:** The prime factors of 28 are 2 and 7, with the largest being 7.  
***
    #include <iostream>
    #include <math.h>
    using namespace std;

    bool isPrime(int n)
    {
        if (n <= 1)
        {
            return false;
        }

        for (int i = 2; i <= sqrt(n); i++)
        {
            if (n % i == 0)
            {
                return false;
            }
        }
        return true;
    }

    int largest_PrimeFactor(int n)
    {
        int large = 0;
        for (int i = 2; i <= n; i++)
        {
            if (n % i == 0 && isPrime(i))
            {
                large = i;
            }
        }
        return large;
    }

    int main()
    {
        int number;
        cout << "Enter the number: ";
        cin >> number;

        int PrimeFactor = largest_PrimeFactor(number);
        cout << "The largest prime factor of " << number << " is " << PrimeFactor << endl;

        return 0;
    }
***