1. **Finding the Sum of Digits of a Number Until Zero**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Mathematical Computations  
**Description:** Write a program to repeatedly sum the digits of a number until the result is zero.  
**Example:**  
**Input:** number = 123  
**Output:** 6  
**Explanation:** Sum of digits is 1 + 2 + 3 = 6; sum of digits of 6 is 6 (which is a single digit).  
***
    #include <iostream>
    using namespace std;

    int sum_UntilZero(int n)
    {
        int digit, sum = 0;
        int x = n;
        while (x != 0)
        {
            digit = x % 10;
            sum = sum + digit;
            x = x / 10;
        }
        return sum;
    }

    int main()
    {
        int number;
        cout << "Enter a number: ";
        cin >> number;

        int result = sum_UntilZero(number);
        cout << "Sum: " << result << endl;

        return 0;
    }
***
2. **Generating a Multiplication Table for a Range**  
**Difficulty:** Easy  
**Topics:** Arrays, Basic Programming  
**Description:** Write a program to generate multiplication tables for numbers within a specified range.  
**Example:**  
**Input:** start = 2, end = 4  
***
    #include <iostream>
    using namespace std;

    void multiplication_range(int start, int end)
    {
        int diff = end - start;
        for (int i = 1; i <= 10; i++)
        {
            for (int j = 0; j <= diff; j++)
            {
                cout << start + j << " x " << i << " = " << (start + j) * i << "\t";
            }
            cout << endl;
        }
    }

    int main()
    {
        int start, end;
        cout << "Enter start and end: ";
        cin >> start >> end;

        if (start <= end)
        {
            multiplication_range(start, end);
        }
        else
        {
            cout << "Provide correct value for start and end!!" << endl;
        }

        return 0;
    }
***
3. **Calculating the Sum of a Series (1 + 1/2 + 1/3 + ... + 1/n)**  
**Difficulty:** Medium  
**Topics:** Mathematical Computations  
**Description:** Write a program to calculate the sum of the series 1 + 1/2 + 1/3 + ... + 1/n up to the nth term.  
**Example:**  
**Input:** n = 4  
**Output:** 2.083333  
**Explanation:** Sum of the series is 1 + 1/2 + 1/3 + 1/4 ≈ 2.083333.  
***
    #include <iostream>
    using namespace std;

    float sum_series(int n)
    {
        float sum = 0.00;
        for (int i = 1; i <= n; i++)
        {
            sum = sum + (1.0 / i);
        }
        return sum;
    }

    int main()
    {
        int n;
        cout << "Enter a number: ";
        cin >> n;

        if (n > 0)
        {
            float result = sum_series(n);
            cout << "Sum: " << result << endl;
        }
        else
        {
            cout << "Enter a valid number!!" << endl;
        }

        return 0;
    }
***
4. **Finding All Pairs of Elements in an Array that Add Up to a Given Sum**  
**Difficulty:** Medium  
**Topics:** Arrays, Hashing  
**Description:** Write a program to find all pairs of elements in an array whose sum equals a specified target.  
**Example:**  
**Input:** array = [1, 2, 3, 4, 5], target = 5  
**Output:** [(1, 4), (2, 3)]  
**Explanation:** Pairs that sum up to 5 are (1, 4) and (2, 3).  
***
    #include <iostream>
    using namespace std;
    #define SIZE 10

    void finding_targetSum(int arr[], int target, int n)
    {
        for (int i = 0; i < n; i++)
        {
            for (int j = i + 1; j < n; j++)
            {
                if (arr[i] + arr[j] == target)
                {
                    cout << "[" << arr[i] << ", " << arr[j] << "]";
                }
            }
        }
    }

    int main()
    {
        int arr[SIZE], target, n;
        cout << "How many elements are there? : ";
        cin >> n;

        cout << "Enter array elements: ";
        for (int i = 0; i < n; i++)
        {
            cin >> arr[i];
        }

        cout << "Enter target: ";
        cin >> target;

        finding_targetSum(arr, target, n);

        return 0;
    }
***
7. **Generating a Matrix with Multiplication Table**  
**Difficulty:** Easy  
**Topics:** Arrays, Matrix Operations  
**Description:** Write a program to generate a matrix where each element at position (i, j) is the product of i and j.  
**Example:**  
**Input:** size = 3  
**Output:**  

1 2 3  
2 4 6  
3 6 9  
***
    #include <iostream>
    using namespace std;

    void generate_MultiplicationMatrix(int n)
    {
        for (int i = 1; i <= n; i++)
        {
            for (int j = 1; j <= n; j++)
            {
                cout << i * j << " ";
            }
            cout << endl;
        }
    }

    int main()
    {
        int size;
        cout << "Enter the size of the matrix: ";
        cin >> size;

        if (size > 0)
        {
            generate_MultiplicationMatrix(size);
        }
        else
        {
            cout << "Provide a better input:(" << endl;
        }

        return 0;
    }
***
9. **Finding the Sum of the First N Odd Numbers**  
**Difficulty:** Easy  
**Topics:** Mathematical Computations  
**Description:** Write a program to calculate the sum of the first N odd numbers.  
**Example:**  
**Input:** N = 5  
**Output:** 25  
**Explanation:** Sum of the first 5 odd numbers (1 + 3 + 5 + 7 + 9) is 25.  
***
    #include <iostream>
    using namespace std;

    int main()
    {
        int num, sum = 0;
        cout << "Enter a number: ";
        cin >> num;

        if (num > 0)
        {
            for (int i = 1, count=0; count < num; i = i + 2, count++)
            {
                sum = sum + i;
            }
        }
        else
        {
            cout << "Provide a better input:(" << endl;
        }

        cout << "Sum of " << num << " Odd numbers: " << sum << endl;

        return 0;
    }
***