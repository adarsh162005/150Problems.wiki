12. **Generating a Matrix of Fibonacci Numbers**  
**Difficulty:** Medium  
**Topics:** Arrays, Matrix Operations  
**Description:** Write a program to generate a matrix where each element is a Fibonacci number.  
**Example:**  
**Input:** size = 3  
**Output:**  

1 1 2  
3 5 8  
13 21 34 
***
    #include <iostream>
    using namespace std;

    void fibonacci_Matrix(int n)
    {
        int f1 = 1, f2 = 1;
        for (int i = 0; i < n; i++)
        {
            for (int j = 0; j < n; j++)
            {
                int f3 = f1 + f2;
                cout << f1 << " ";
                f1 = f2;
                f2 = f3;
            }
            cout << endl;
        }
    }

    int main()
    {
        int size;
        cout << "Enter the size: ";
        cin >> size;

        fibonacci_Matrix(size);

        return 0;
    }
***
13. **Finding the Sum of the First N Prime Numbers**  
**Difficulty:** Medium  
**Topics:** Prime Numbers, Mathematical Computations  
**Description:** Write a program to calculate the sum of the first N prime numbers.  
**Example:**  
**Input:** N = 4  
**Output:** 17  
**Explanation:** The sum of the first 4 prime numbers (2 + 3 + 5 + 7) is 17.  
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

    int primeNumber_Sum(int n)
    {
        int count = 0, current = 2, sum = 0;
        while (count < n)
        {
            if (isPrime(current))
            {
                sum = sum + current;
                count++;
            }
            current++;
        }
        return sum;
    }

    int main()
    {
        int n;
        cout << "Enter no of Prime Numbers: ";
        cin >> n;

        int result = primeNumber_Sum(n);
        cout << "The sum of First " << n << " Prime Numbers is " << result << endl;

        return 0;
    }
***
19. **Checking for Perfect Squares in a Range**  
**Difficulty:** Easy  
**Topics:** Mathematical Computations  
**Description:** Write a program to check which numbers in a given range are perfect squares.  
**Example:**  
**Input:** start = 1, end = 10  
**Output:** [1, 4, 9]  
**Explanation:** Perfect squares between 1 and 10 are 1, 4, and 9.  
***
    #include <iostream>
    #include <cmath>
    using namespace std;

    void perfectSquares_Range(int start, int end)
    {
        for (int i = start; i <= end; i++)
        {
            if (sqrt(i) * sqrt(i) == i)
            {
                cout << i << " ";
            }
        }
        cout << endl;
    }

    int main()
    {
        int start, end;
        cout << "Enter start and end: ";
        cin >> start >> end;

        if (start > end)
        {
            return -1;
        }
        else
        {
            perfectSquares_Range(start, end);
        }

        return 0;
    }
***
20. **Finding the Sum of Diagonal Elements in a Matrix**  
**Difficulty:** Easy  
**Topics:** Matrix Operations  
**Description:** Write a program to calculate the sum of the diagonal elements in a square matrix.  
**Example:**  
**Input:** matrix = [1, 2, 3], [4, 5, 6], [7, 8, 9]   
**Output:** 15  
**Explanation:** The sum of the diagonal elements (1 + 5 + 9) is 15.  
***
    #include <iostream>
    using namespace std;
    #define SIZE 20

    int sumOf_DiagonalElements(int arr[SIZE][SIZE], int a, int b)
    {
        int sum = 0;
        for (int i = 0; i < a; i++)
        {
            for (int j = 0; j < b; j++)
            {
                if (i == j)
                {
                    sum = sum + arr[i][j];
                }
            }
        }
        return sum;
    }

    int main()
    {
        int a, b;
        int arr[SIZE][SIZE];
        cout << "Enter size of the array: ";
        cin >> a >> b;

        cout << "Enter array elements: " << endl;
        for (int i = 0; i < a; i++)
        {
            for (int j = 0; j < b; j++)
            {
                cin >> arr[i][j];
            }
        }

        int result = sumOf_DiagonalElements(arr, a, b);
        cout << "The sum of Diagonal elements of the Matrix is " << result << endl;

        return 0;
    }
***
21. **Finding the Second Smallest Number in an Array**  
**Difficulty:** Easy  
**Topics:** Arrays  
**Description:** Write a program to find the second smallest number in an array.  
**Example:**  
**Input:** array = [12, 13, 1, 10, 34, 1]  
**Output:** 10  
**Explanation:** The second smallest number in the array is 10.  
***
    #include <iostream>
    using namespace std;
    #define SIZE 20

    void sort_array(int arr[], int n)
    {
        for (int i = 0; i < n; i++)
        {
            for (int j = 0; j < n - i - 1; j++)
            {
                if (arr[j] > arr[j + 1])
                {
                    swap(arr[j], arr[j + 1]);
                }
            }
        }
    }

    int main()
    {
        int n;
        int arr[SIZE];
        cout << "Enter size of the array: ";
        cin >> n;

        if (n < 2)
        {
            cout << "Enter more elements!!" << endl;
            return -1;
        }

        cout << "Enter array elements: " << endl;
        for (int i = 0; i < n; i++)
        {
            cin >> arr[i];
        }

        sort_array(arr, n);

        cout << "The Second Smallest element in the Matrix is " << arr[1] << endl;

        return 0;
    }
***
                                    22 Already Done(Pascal's Triangle)
***
23. **Finding the Sum of Digits of the Product of Two Numbers**  
**Difficulty:** Easy  
**Topics:** Mathematical Computations  
**Description:** Write a program to find the sum of the digits of the product of two given numbers.  
**Example:**  
**Input:** number1 = 12, number2 = 34  
**Output:** 12  
**Explanation:** The product of 12 and 34 is 408, and the sum of its digits is 4 + 0 + 8 = 12.  
***
    #include <iostream>
    using namespace std;

    int sum_ofDigits(int n1, int n2)
    {
        int num = n1 * n2;
        int sum = 0, digit;
        while (num != 0)
        {
            digit = num % 10;
            sum = sum + digit;
            num = num / 10;
        }
        return sum;
    }

    int main()
    {
        int num1, num2;
        cout << "Enter two numbers: ";
        cin >> num1 >> num2;

        int result = sum_ofDigits(num1, num2);
        cout << "The sum of digits of product of " << num1 << " and " << num2 << " is " << result << endl;

        return 0;
    }
***
25. **Generating a Matrix with Alternating 0's and 1's**  
**Difficulty:** Easy  
**Topics:** Arrays, Matrix Operations  
**Description:** Write a program to generate a matrix where the elements alternate between 0 and 1.  
**Example:**  
**Input:** size = 3  
**Output:**  

0 1 0  
1 0 1  
0 1 0  
***
    #include <iostream>
    using namespace std;

    void matrix0and1(int size)
    {
        for (int i = 0; i < size; i++)
        {
            for (int j = 0; j < size; j++)
            {
                if ((i + j) % 2 == 0)
                {
                    cout << "0 ";
                }
                else
                {
                    cout << "1 ";
                }
            }
            cout << endl;
        }
    }

    int main()
    {
        int size;
        cout << "Enter the size of the matrix: ";
        cin >> size;

        matrix0and1(size);

        return 0;
    }
***
28. **Generating a Right-Angle Triangle Pattern of Numbers**  
**Difficulty:** Easy  
**Topics:** Patterns  
**Description:** Write a program to create a right-angle triangle pattern with numbers.  
**Example:**  
**Input:** height = 4  
**Output:**  

1  
12  
123  
1234  
***
    #include <iostream>
    using namespace std;

    void right_angledTriangle(int h)
    {
        for (int i = 0; i < h; i++)
        {
            int count = 1;
            for (int j = 0; j <= i; j++)
            {
                cout << count << " ";
                count++;
            }
            cout << endl;
        }
    }

    int main()
    {
        int height;
        cout << "Enter the height of Right angled Triangle: ";
        cin >> height;

        right_angledTriangle(height);

        return 0;
    }
***
29. **Finding All Divisors of the Product of Two Numbers**  
**Difficulty:** Medium  
**Topics:** Number Theory  
**Description:** Write a program to find all divisors of the product of two given numbers.  
**Example:**  
**Input:** number1 = 6, number2 = 10  
**Output:** [1, 2, 3, 5, 6, 10, 15, 30]  
**Explanation:** The product of 6 and 10 is 60, and its divisors are listed.  
***
    #include <iostream>
    using namespace std;

    void divisors(int num)
    {
        for (int i = 1; i < num; i++)
        {
            if (num % i == 0)
            {
                cout << i << " ";
            }
        }
        cout << endl;
    }

    int main()
    {
        int num1, num2;
        cout << "Enter two numbers: ";
        cin >> num1 >> num2;

        int num = num1 * num2;
        cout << "The product of " << num1 << " and " << num2 << " is " << num << ", and its divisors are listed:" << endl;
        divisors(num);

        return 0;
    }
***