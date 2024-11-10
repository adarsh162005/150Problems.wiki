31. **Calculating the Sum of the First N Fibonacci Numbers**  
**Difficulty:** Medium  
**Topics:** Fibonacci Sequence, Mathematical Computations  
**Description:** Write a program to calculate the sum of the first N Fibonacci numbers.  
**Example:**  
**Input:** N = 5  
**Output:** 12  
**Explanation:** The first 5 Fibonacci numbers are 1, 1, 2, 3, 5, and their sum is 12.  
***
    #include <iostream>
    using namespace std;

    int fibonacci_Sum(int n)
    {
        int f1 = 1, f2 = 1;
        int sum = 2;
        for (int i = 3; i <= n; i++)
        {
            int f3 = f1 + f2;
            sum = sum + f3;
            f1 = f2;
            f2 = f3;
        }
        return sum;
    }

    int main()
    {
        int n;
        cout << "Enter the no of numbers: ";
        cin >> n;

        int sum = fibonacci_Sum(n);
        cout << "The sum of first " << n << " Fibonacci numbers is: " << sum << endl;

        return 0;
    }
***
33. **Finding the Median of a List of Numbers**  
**Difficulty:** Medium  
**Topics:** Sorting, Mathematical Computations  
**Description:** Write a program to find the median value of a list of numbers.  
**Example:**  
**Input:** list = [3, 1, 4, 1, 5]  
**Output:** 3  
**Explanation:** After sorting the list to [1, 1, 3, 4, 5], the median is 3.  
***
    #include <iostream>
    using namespace std;
    #define SIZE 20

    void sort_array(int array[], int n)
    {
        for (int i = 0; i < n; i++)
        {
            for (int j = 0; j < n - i - 1; j++)
            {
                if (array[j] > array[j + 1])
                {
                    swap(array[j], array[j + 1]);
                }
            }
        }
    }

    int median_ofArray(int array[], int n)
    {
        int median;
        sort_array(array, n);
        if (n % 2 != 0)
        {
            median = array[n / 2];
        }
        else
        {
            median = (array[n / 2] + array[(n / 2) - 1]) / 2;
        }
        return median;
    }

    int main()
    {
        int array[SIZE], n;
        cout << "Enter the size of the array: ";
        cin >> n;

        cout << "Enter the elements of the array: ";
        for (int i = 0; i < n; i++)
        {
            cin >> array[i];
        }

        int median = median_ofArray(array, n);
        cout << "Median is: " << median << endl;

        return 0;
    }
***
35. **Generating a Matrix with a Diagonal Pattern**  
**Difficulty:** Medium  
**Topics:** Matrix Operations  
**Description:** Write a program to create a matrix where elements form diagonal lines of a given pattern.  
**Example:**  
**Input:** size = 4  
**Output:**  

1 0 0 0  
1 1 0 0  
1 1 1 0  
1 1 1 1  
***
    #include <iostream>
    using namespace std;

    void diagonal_Pattern(int n)
    {
        for (int i = 0; i < n; i++)
        {
            for (int j = 0; j < n; j++)
            {
                if (j <= i)
                {
                    cout << "1 ";
                }
                else
                {
                    cout << "0 ";
                }
            }
            cout << endl;
        }
    }

    int main()
    {
        int size;
        cout << "Enter the size: ";
        cin >> size;

        diagonal_Pattern(size);

        return 0;
    }
***
36. **Finding the Sum of the First N Even Numbers**  
**Difficulty:** Easy  
**Topics:** Mathematical Computations  
**Description:** Write a program to calculate the sum of the first N even numbers.  
**Example:**  
**Input:** N = 4  
**Output:** 20  
**Explanation:** The first 4 even numbers are 2, 4, 6, 8, and their sum is 20.  
***
    #include <iostream>
    using namespace std;

    int sum_OfEvenNumbers(int n)
    {
        int sum = 0;
        int current = 2;
        for (int i = 0; i < n; i++)
        {
            sum = sum + current;
            current = current + 2;
        }
        return sum;
    }

    int main()
    {
        int n;
        cout << "Enter the number: ";
        cin >> n;

        int sum = sum_OfEvenNumbers(n);
        cout << "The sum of first " << n << " Even numbers is: " << sum << endl;

        return 0;
    }
***
37. **Finding the Count of Digits Greater Than a Specific Value**  
**Difficulty:** Easy  
**Topics:** Mathematical Computations  
**Description:** Write a program to count how many digits in a number are greater than a specific value.  
**Example:**  
**Input:** number = 54321, value = 3  
**Output:** 2  
**Explanation:** The digits greater than 3 in 54321 are 5, and 4, so the count is 2.  
***
    #include <iostream>
    using namespace std;

    int greater_ThanValue(int number, int value)
    {
        int digit, count = 0;
        while (number != 0)
        {
            digit = number % 10;
            if (digit > value)
            {
                count++;
            }
            number = number / 10;
        }
        return count;
    }

    int main()
    {
        int number, value;
        cout << "Enter the number: ";
        cin >> number;

        cout << "Enter the value: ";
        cin >> value;

        int count = greater_ThanValue(number, value);
        cout << "The no of digits greater than " << value << " is: " << count << endl;

        return 0;
    }
***
38. **Generating a Pattern of Prime Numbers**  
**Difficulty:** Medium  
**Topics:** Prime Numbers, Patterns  
**Description:** Write a program to generate a pattern where each row contains the first few prime numbers.  
**Example:**  
**Input:** rows = 3  
**Output:**  

2  
2 3  
2 3 5  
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

    void prime_Pattern(int n)
    {
        int currentNo = 2;
        for (int i = 0; i <= n; i++)
        {
            currentNo = 2;
            int printed = 0;
            while(printed < i)
            {
                if (isPrime(currentNo))
                {
                    cout << currentNo << " ";
                    printed++;
                }
                currentNo++;
            }
            cout << endl;
        }
    }

    int main()
    {
        int rows;
        cout << "Enter no of rows: ";
        cin >> rows;

        prime_Pattern(rows);

        return 0;
    }
***
39. **Finding the Common Elements in Two Arrays**  
**Difficulty:** Medium  
**Topics:** Arrays  
**Description:** Write a program to find common elements between two arrays.  
**Example:**  
**Input:** array1 = [1, 2, 3, 4], array2 = [3, 4, 5, 6]  
**Output:** [3, 4]  
**Explanation:** The common elements between the two arrays are 3 and 4.  
***
    #include <iostream>
    using namespace std;
    #define SIZE 20

    void common_Elements(int arr1[], int arr2[], int n)
    {
        cout<<"The common elements between two arrays are: ";
        for (int i = 0; i < n; i++)
        {
            for (int j = 0; j < n; j++)
            {
                if (arr1[i] == arr2[j])
                {
                    cout << arr1[i] << " ";
                }
            }
        }
        cout << endl;
    }

    int main()
    {
        int arr1[SIZE], arr2[SIZE], m, n, p;
        cout << "Enter the size of two arrays respectively: ";
        cin >> m >> n;

        if (m > n)
        {
            p = m;
        }
        else
        {
            p = n;
        }

        cout << "Enter the elements of Array 1: ";
        for (int i = 0; i < m; i++)
        {
            cin >> arr1[i];
        }

        cout << "Enter the elements of Array 2: ";
        for (int i = 0; i < n; i++)
        {
            cin >> arr2[i];
        }

        common_Elements(arr1, arr2, p);

        return 0;
    }
***
40. **Finding the Sum of the Squares of All Even Numbers Up to N**  
**Difficulty:** Medium  
**Topics:** Mathematical Computations  
**Description:** Write a program to calculate the sum of squares of all even numbers up to a given N.  
**Example:**  
**Input:** N = 4  
**Output:** 20  
**Explanation:** The even numbers up to 4 are 2 and 4, and their squares are 4 and 16. The sum is 20.  
***
    #include <iostream>
    using namespace std;

    int sum_OfSquares(int n)
    {
        int sum = 0;
        for (int i = 2; i <= n; i = i + 2)
        {
            sum = sum + (i * i);
        }
        return sum;
    }

    int main()
    {
        int n;
        cout << "Enter a number: ";
        cin >> n;

        int sum = sum_OfSquares(n);
        cout << "The sum of squares of even numbers is upto " << n << " is: " << sum << endl;

        return 0;
    }
***