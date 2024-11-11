41. **Generating a Pattern of Increasing Numbers**  
**Difficulty:** Easy  
**Topics:** Patterns  
**Description:** Write a program to create a pattern where numbers increase with each row.  
**Example:**  
**Input:** rows = 3   
**Output:**  

1  
12  
123  
***
    #include <iostream>
    using namespace std;

    void increasing_Pattern(int n)
    {
        for (int i = 0; i < n; i++)
        {
            int current = 1;
            for (int j = 0; j <= i; j++)
            {
                cout << current << " ";
                current++;
            }
            cout << endl;
        }
    }

    int main()
    {
        int rows;
        cout << "Enter no of rows: ";
        cin >> rows;

        increasing_Pattern(rows);

        return 0;
    }
***
42. **Finding the Largest Element in Each Row of a Matrix**  
**Difficulty:** Easy  
**Topics:** Matrix Operations  
**Description:** Write a program to find the largest element in each row of a matrix.  
**Example:**  
**Input:** matrix = [1, 2, 3], [4, 5, 6], [7, 8, 9]  
**Output:** [3, 6, 9]  
**Explanation:** The largest elements in each row are 3, 6, and 9.  
***
    #include <iostream>
    using namespace std;
    #define SIZE 20

    void largest_EachRow(int arr[SIZE][SIZE], int m, int n)
    {
        cout << "The largest elements in each row are: ";
        for (int i = 0; i < m; i++)
        {
            int large = arr[i][0];
            for (int j = 0; j < n; j++)
            {
                if (arr[i][j] > large)
                {
                    large = arr[i][j];
                }
            }
            cout << large << " ";
        }
        cout << endl;
    }

    int main()
    {
        int m, n, arr[SIZE][SIZE];
        cout << "Enter the no of rows: ";
        cin >> m;
        cout << "Enter the no of columns: ";
        cin >> n;

        cout << "Enter the array elements: " << endl;
        for (int i = 0; i < m; i++)
        {
            for (int j = 0; j < n; j++)
            {
                cin >> arr[i][j];
            }
        }

        largest_EachRow(arr, m, n);

        return 0;
    }
***
49. **Finding the Difference Between the Sum of Even and Odd Numbers in an Array**  
**Difficulty:** Easy  
**Topics:** Arrays, Mathematical Computations  
**Description:** Write a program to calculate the difference between the sum of even and odd numbers in an array.  
**Example:**  
**Input:** array = [1, 2, 3, 4, 5, 6]  
**Output:** 4  
**Explanation:** The sum of even numbers is 12, and the sum of odd numbers is 9. The difference is 3.  
***
    #include <iostream>
    using namespace std;
    #define SIZE 20

    int sum_Even(int arr[], int n)
    {
        int sum = 0;
        for (int i = 0; i < n; i++)
        {
            if (arr[i] % 2 == 0)
            {
                sum = sum + arr[i];
            }
        }
        return sum;
    }

    int sum_Odd(int arr[], int n)
    {
        int sum = 0;
        for (int i = 0; i < n; i++)
        {
            if (arr[i] % 2 != 0)
            {
                sum = sum + arr[i];
            }
        }
        return sum;
    }

    int main()
    {
        int arr[SIZE], n, diff;
        cout << "Enter the size of the array: ";
        cin >> n;

        cout << "Enter the size of the array: ";
        for (int i = 0; i < n; i++)
        {
            cin >> arr[i];
        }

        int sum_even = sum_Even(arr, n);
        int sum_odd = sum_Odd(arr, n);
        if (sum_even > sum_odd)
        {
            diff = sum_even - sum_odd;
        }
        else if (sum_odd > sum_even)
        {
            diff = sum_odd - sum_even;
        }
        else
        {
            diff = 0;
        }

        cout << "The sum of Even numbers is " << sum_even << ", and the sum of Odd numbers is " << sum_odd;
        cout << ". The difference is " << diff << endl;

        return 0;
    }
***
50. **Generating a Triangle Pattern of Stars with a Given Height**  
**Difficulty:** Easy  
**Topics:** Patterns  
**Description:** Write a program to create a triangle pattern of stars with a specified height.  
**Example:**  
**Input:** height = 4  
**Output:**  

        *  
        **  
        ***  
        ****  
***
    #include <iostream>
    using namespace std;

    void pattern_Triangle(int n)
    {
        for (int i = 0; i <= n; i++)
        {
            for (int j = 0; j < i; j++)
            {
                cout << "* ";
            }
            cout << endl;
        }
    }

    int main()
    {
        int height;
        cout << "Enter the height of the pattern: ";
        cin >> height;

        pattern_Triangle(height);

        return 0;
    }
***