30. **Finding Missing Numbers in a Sequence**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Arrays  
**Description:** Write a program to find missing numbers in a sequence from 1 to n.  
**Example:**  
**Input:** sequence = [1, 2, 4, 5]  
**Output:** [3]  
**Explanation:** The missing number in the sequence from 1 to 5 is 3.  
***
    #include <iostream>
    using namespace std;
    #define SIZE 20

    int missing_number(int a[], int size)
    {
        int common_difference = (a[size - 1] - a[0]) / (size - 1);

        for (int i = 0; i < size - 1; i++)
        {
            if (a[i + 1] - a[i] != common_difference)
            {
                return a[i] + common_difference;
            }
        }
        return -1;
    }

    int main()
    {
        int n;
        int arr[SIZE];
        cout << "Enter the size of the array: ";
        cin >> n;

        cout << "Enter numbers: ";
        for (int i = 0; i < n; i++)
        {
            cin >> arr[i];
        }

        int missingNumber = missing_number(arr, n);

        if (missingNumber == -1)
        {
            cout << "No missing number found!" << endl;
        }
        else
        {
            cout << "Missing number in the sequence is: " << missingNumber << endl;
        }
        return 0;
    }
***
31. **Generating a Pascal’s Triangle**  
**Difficulty:** Medium  
**Topics:** Arrays, Mathematical Computations  
**Description:** Write a program to generate Pascal's Triangle up to a given number of rows.  
**Example:**  
**Input:** rows = 4  
**Output:**  

1  
1 1  
1 2 1  
1 3 3 1  
**Explanation:** Pascal's Triangle with 4 rows is generated.  
***
    #include <iostream>
    using namespace std;

    void pascal_triangle(int num)
    {
        for(int i=0; i<num; i++)
        {
            int count=1;
            for(int j=0; j <= i; j++)
            {
                    cout<<count<<" ";
                    count = count * (i - j)/(j + 1);
            }
            cout<<endl;
        }
    }

    int main()
    {
        int rows;
        cout<<"Enter no of rows: ";
        cin>>rows;

        pascal_triangle(rows);
        return 0;
    }
***
32. **Finding the Median of an Array**  
**Difficulty:** Medium  
**Topics:** Arrays, Sorting  
**Description:** Write a program to find the median of an array of numbers.  
**Example:**  
**Input:** array = [3, 1, 2, 4, 5]  
**Output:** 3  
**Explanation:** The median of the sorted array [1, 2, 3, 4, 5] is 3.  
***
    #include <iostream>
    using namespace std;
    #define SIZE 20

    void sort_array(int a[], int size)
    {
        // Sorting an Array in Ascending Order
        for (int i = 0; i < size; i++)
        {
            for (int j = 0; j < size - 1 - i; j++)
            {
                if (a[j] > a[j + 1])
                {
                    int temp = a[j];
                    a[j] = a[j + 1];
                    a[j + 1] = temp;
                }
            }
        }
    }

    int evenMedian_ofArray(int a[], int size)
    {
        sort_array(a, size);

        int x = (a[size / 2] + (a[(size / 2) - 1])) / 2;
        return x;
    }

    int oddMedian_ofArray(int a[], int size)
    {
        sort_array(a, size);

        int x = a[size / 2];
        return x;
    }

    int main()
    {
        int array[SIZE], size;
        cout << "Enter size of the array: ";
        cin >> size;

        cout << "Enter elements of the array: ";
        for (int i = 0; i < size; i++)
        {
            cin >> array[i];
        }

        if (size % 2 == 0)
        {
            int median = evenMedian_ofArray(array, size);
            cout << "Median is: " << median << endl;
        }
        else
        {
            int median = oddMedian_ofArray(array, size);
            cout << "Median is: " << median << endl;
        }

        return 0;
    }
***
33. **Calculating the Power of a Number**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Mathematical Computations  
**Description:** Write a program to calculate the power of a number.  
**Example:**  
**Input:** base = 2, exponent = 3  
**Output:** 8  
**Explanation:** 2 raised to the power of 3 is 8.  
***
    #include <iostream>
    #include <cmath>
    using namespace std;

    int main()
    {
        int base, exponent;
        cout << "Enter base and exponent: ";
        cin >> base >> exponent;

        cout << base << " to the power of " << exponent << " is: " << pow(base, exponent) << endl;
    }
***
34. **Checking for an Anagram**  
**Difficulty:** Easy  
**Topics:** String Manipulation  
**Description:** Write a program to check if two strings are anagrams.  
**Example:**  
**Input:** string1 = "listen", string2 = "silent"  
**Output:** True  
**Explanation:** "listen" and "silent" are anagrams of each other.  
***
    #include <iostream>
    #include <cstring>
    using namespace std;

    bool anagram(string s1, string s2)
    {
        if (s1.length() != s2.length())
        {
            return false;
        }

        int char_count[256] = {0};
        for (int i = 0; i < s1.length(); i++)
        {
            char_count[s1[i]]++;
            char_count[s2[i]]--;
        }

        for (int i = 0; i < 256; i++)
        {
            if (char_count[i] != 0)
            {
                return false;
            }
        }
        return true;
    }

    int main()
    {
        string string1, string2;
        cout << "Enter String 1: ";
        getline(cin, string1);
        cout << "Enter String 2: ";
        getline(cin, string2);

        if (anagram(string1, string2) == true)
        {
            cout << "Yes, " << string1 << " and " << string2 << " are Anagrams" << endl;
        }
        else
        {
            cout << "No, " << string1 << " and " << string2 << " are not Anagrams" << endl;
        }
        return 0;
    }
***