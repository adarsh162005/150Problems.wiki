13. **Reversing a String**  
**Difficulty:** Easy  
**Topics:** Basic Programming, String Manipulation  
**Description:** Write a program to reverse a given string.  
**Example:**  
**Input:** string = "programming"  
**Output:** "gnimmargorp"  
**Explanation:** The reversed string of "programming" is "gnimmargorp".  
***
    #include <iostream>
    #include <string>
    using namespace std;

    string reverse_string(string a)
    {
        string str;
        for (int i = a.length() - 1; i >= 0; i--)
        {
            str += a[i];
        }
        return str;
    }

    int main()
    {
        string word;
        cout << "Enter a string: ";
        getline(cin, word);

        string reversed_word = reverse_string(word);
        cout << "Reversed String: " << reversed_word << endl;
    }
***
14. **Finding the Largest and Smallest Numbers in an Array**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Arrays  
**Description:** Write a program to find the largest and smallest numbers in an array.  
**Example:**  
**Input:** array = [4, 7, 1, 8, 5]  
**Output:** Largest: 8, Smallest: 1  
**Explanation:** The largest number in the array is 8 and the smallest is 1.  
***
    #include <iostream>
    using namespace std;
    #define SIZE 10

    int find_max(int a[])
    {
        int max_value = a[0];
        for (int i = 0; i < SIZE; i++)
        {
            if (a[i] > max_value)
            {
                max_value = a[i];
            }
        }
        return max_value;
    }

    int find_min(int a[])
    {
        int min_value = a[0];
        for (int i = 0; i < SIZE; i++)
        {
            if (a[i] < min_value)
            {
                min_value = a[i];
            }
        }
        return min_value;
    }

    int main()
    {
        int arr[SIZE], n;
        cout << "How many elements do you want to store in array? : ";
        cin >> n;
        cout << "Enter the elements into the array: ";
        for (int i = 0; i < n; i++)
        {
            cin >> arr[i];
        }

        int min_value = find_min(arr);
        int max_value = find_max(arr);

        cout << "The largest Number in the array is: " << max_value << endl;
        cout << "The smallest Number in the array is: " << min_value << endl;
    }
***
15. **Sorting an Array**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Sorting Algorithms  
**Description:** Write a program to sort an array of numbers in ascending order.  
**Example:**  
**Input:** array = [3, 1, 4, 1, 5, 9]  
**Output:** [1, 1, 3, 4, 5, 9]  
**Explanation:** The array sorted in ascending order is [1, 1, 3, 4, 5, 9].  
***
    #include <iostream>
    using namespace std;
    #define SIZE 10

    void sort_array(int arr[], int s) // We can return anything for an array, therefore 'void'
    {
        for (int i = 0; i < s; i++)
        {
            for (int j = 0; j < s - 1 - i; j++)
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

    int main()
    {
        int A[SIZE], n;
        cout << "How many elements do you want to store in array? : ";
        cin >> n;
        cout << "Enter the elements into the array: ";
        for (int i = 0; i < n; i++)
        {
            cin >> A[i];
        }

        sort_array(A, n);
        cout << "Sorted Array: " << endl;
        for (int i = 0; i < n; i++)
        {
            cout << A[i] << " ";
        }
    }
***
16. **Finding the Sum of Elements in an Array**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Arrays  
**Description:** Write a program to find the sum of elements in an array.  
**Example:**  
**Input:** array = [1, 2, 3, 4, 5]  
**Output:** 15  
**Explanation:** The sum of the elements in the array is 15.  
***
    #include <iostream>
    using namespace std;
    #define SIZE 10

    int array_sum(int arr[], int s)
    {
        int sum = 0;
        for (int i = 0; i < s; i++)
        {
            sum = sum + arr[i];
        }
        return sum;
    }

    int main()
    {
        int A[SIZE], n;
        cout << "How many elements do you want to store in array? : ";
        cin >> n;
        cout << "Enter the elements into the array: ";
        for (int i = 0; i < n; i++)
        {
            cin >> A[i];
        }

        int sum_of_array = array_sum(A, n);
        cout << "The sum of elements in the array is: " << sum_of_array << endl;
    }
***
17. **Checking for Armstrong Numbers in a Range**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Number Theory  
**Description:** Write a program to find all Armstrong numbers within a given range.  
**Example:**  
**Input:** range = [1, 500]  
**Output:** [1, 153, 370, 371, 407]  
**Explanation:** Armstrong numbers between 1 and 500 are 1, 153, 370, 371, and 407.  
***
    #include <iostream>
    #include <cmath>
    using namespace std;
    #define SIZE 100

    void check_armstrong(int x, int y)
    {
        for(int i = x; i <= y; i++)
        {
            int num = i;
            int sum = 0;
            int digits = 0;
        
            int temp = num;
            while(temp != 0)
            {
                temp /= 10;
                digits++;
            }

            temp = num;
            while(temp != 0)
            {
                int digit = temp % 10;
                sum += pow(digit, digits); 
                temp /= 10;
            }

            if(sum == num)
            {
                cout << num << " ";
            }
        }
        cout << endl;
    }

    int main()
    {
        int a, b;
        cout << "Enter Range: ";
        cin >> a >> b;

        cout << "Armstrong numbers between " << a << " and " << b << " are: ";
        check_armstrong(a, b);
    }
***
18. **Generating Multiplication Tables**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Mathematical Computations  
**Description:** Write a program to generate multiplication tables for a given number.  
**Example:**  
**Input:** number = 4  
**Output:**  

4 x 1 = 4  
4 x 2 = 8  
4 x 3 = 12  
4 x 4 = 16  
4 x 5 = 20  
***
    #include <iostream>
    using namespace std;

    void table(int x)
    {
        for (int i = 1; i <= 10; i++)
        {
            cout << x << " x " << i << " = " << x * i << endl;
        }
    }

    int main()
    {
        int a;
        cout << "Enter a number: ";
        cin >> a;

        cout << "Table of " << a << " is: " << endl;
        table(a);
    }
***