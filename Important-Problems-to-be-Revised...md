30. Finding Missing Numbers in a Sequence  
Difficulty: Easy  
Topics: Basic Programming, Arrays  
Description: Write a program to find missing numbers in a sequence from 1 to n.  
Example:  
Input: sequence = [1, 2, 4, 5]  
Output: [3]  
Explanation: The missing number in the sequence from 1 to 5 is 3.  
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