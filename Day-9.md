44. **Finding the Average of Numbers in an Array**  
**Difficulty:** Easy  
**Topics:** Arrays, Mathematical Computations  
**Description:** Write a program to calculate the average of numbers in an array.  
**Example:**  
**Input:** array = [1, 2, 3, 4, 5]  
**Output:** 3  
**Explanation:** The average of the numbers is (1 + 2 + 3 + 4 + 5) / 5 = 3.  
***
    #include <iostream>
    using namespace std;
    #define SIZE 20

    float array_average(int arr[], int n)
    {
        int sum = 0, avg;
        for (int i = 0; i < n; i++)
        {
            sum = sum + arr[i];
        }
        avg = sum / n;
        return avg;
    }

    int main()
    {
        int array[SIZE], n;
        cout << "Enter no of array elements: ";
        cin >> n;
        cout << "Enter array elements: ";

        for (int i = 0; i < n; i++)
        {
            cin >> array[i];
        }

        float average = array_average(array, n);
        cout << "The average is: " << average << endl;

        return 0;
    }
***
45. **Finding the Mode of Numbers in an Array**  
**Difficulty:** Medium  
**Topics:** Arrays, Statistical Analysis  
**Description:** Write a program to find the mode (most frequent number) in an array.  
**Example:**  
**Input:** array = [1, 2, 2, 3, 4, 4, 4]  
**Output:** 4  
**Explanation:** The most frequent number in the array is 4.  
***
    #include <iostream>
    using namespace std;
    #define SIZE 20

    void sort_Array(int arr[], int n)
    {
        for (int i = 0; i < n; i++)
        {
            for (int j = 0; j < n - i - 1; j++)
            {
                if (arr[j] > arr[j + 1])
                {
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                }
            }
        }
    }

    int find_mode(int arr[], int n)
    {
        sort_Array(arr, n);
        int mode = arr[0];
        int current_count = 1, max_count = 1;
        for (int i = 1; i < n; i++)
        {
            if (arr[i] == arr[i-1])
            {
                current_count++;
            }
            else
            {
                current_count = 1;
            }

            if(current_count > max_count)
            {
                max_count = current_count;
                mode = arr[i];
            }
        }
        return mode;
    }

    int main()
    {
        int array[SIZE], n;
        cout << "Enter no of array elements: ";
        cin >> n;
        cout << "Enter array elements: ";

        for (int i = 0; i < n; i++)
        {
            cin >> array[i];
        }

        int mode = find_mode(array, n);
        cout << "The most frequent number in the array is: " << mode << endl;

        return 0;
    }
***
46. **Determining the Length of a String Without Using Built-In Functions**  
**Difficulty:** Medium  
**Topics:** String Manipulation  
**Description:** Write a program to determine the length of a string without using built-in functions.  
**Example:**  
**Input:** string = "hello"  
**Output:** 5  
**Explanation:** The length of the string "hello" is determined without using built-in functions.  
***
    #include <iostream>
    using namespace std;

    int str_len(string str)
    {
        int count = 0;
        while (str[count] != '\0')
        {
            count++;
        }
        return count;
    }

    int main()
    {
        string str;
        cout << "Enter a string: ";
        getline(cin, str);

        int result = str_len(str);
        cout << "The length of the string " << str << " is: " << result << endl;

        return 0;
    }
***
47. **Generating a Number Pyramid**  
**Difficulty:** Medium  
**Topics:** Patterns, Basic Programming  
**Description:** Write a program to generate a pyramid of numbers (e.g., 1, 12, 123, etc.).  
**Example:**  
**Input:** rows = 4  
**Output:**  

1  
12  
123  
1234  
**Explanation:** A number pyramid with 4 rows is generated.  
***
    #include <iostream>
    using namespace std;

    void pyramid_pattern(int n)
    {
        for (int i = 1; i <= n; i++)
        {
            for (int j = 1; j <= i; j++)
            {
                cout << j << " ";
            }
            cout << endl;
        }
    }

    int main()
    {
        int rows;
        cout << "Enter rows: ";
        cin >> rows;

        pyramid_pattern(rows);

        return 0;
    }
***
48. **Finding the Sum of Prime Factors of a Number**  
**Difficulty:** Medium  
**Topics:** Number Theory, Mathematical Computations  
**Description:** Write a program to find the sum of the prime factors of a given number.  
**Example:**  
**Input:** number = 12  
**Output:** 5  
**Explanation:** The prime factors of 12 are 2 and 3, and their sum is 2 + 3 = 5.  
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

        for (int i = 1; i <= num; i++)
        {
            if (num % i == 0)
            {
                count++;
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

    int sum_ofPrime(int n)
    {
        int sum = 0;
        for (int i = 1; i <= n; i++)
        {
            if (n % i == 0 && isPrime(i))   //This condition is important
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

        int result = sum_ofPrime(number);
        cout << "The sum of Prime factors of " << number << " is: " << result << endl;

        return 0;
    }
***
49. **Finding the Second Largest Number in an Array**  
**Difficulty:** Medium  
**Topics:** Arrays, Sorting  
**Description:** Write a program to find the second largest number in an array.  
**Example:**  
**Input:** array = [10, 20, 4, 45, 99]  
**Output:** 45  
**Explanation:** The second largest number in the array is 45.  
***
    #include <iostream>
    using namespace std;
    #define SIZE 20

    int second_largest(int arr[], int n)
    {
        int largest = arr[0], second_large = -1;
        for (int i = 1; i < n; i++)
        {
            if (arr[i] > largest)
            {
                second_large = largest;
                largest = arr[i];
            }
            else if (arr[i] > second_large && arr[i] != largest)
            {
                second_large = arr[i];
            }
        }
        return second_large;
    }

    int main()
    {
        int arr[SIZE], n;
        cout << "Enter the size of the array: ";
        cin >> n;

        cout << "Enter array elements: ";
        for (int i = 0; i < n; i++)
        {
            cin >> arr[i];
        }

        int second_Largest = second_largest(arr, n);
        if (second_Largest != -1)
        {
            cout << "The second largest number in the array is: " << second_Largest << endl;
        }

        return 0;
    }
***