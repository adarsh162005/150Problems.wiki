5. **Generating the Fibonacci Series**   
**Difficulty:** Easy  
**Topics:** Basic Programming, Sequences  
**Description:** Write a program to generate the Fibonacci series up to a given number.  
**Example:**  
**Input:** limit = 10  
**Output:** [0, 1, 1, 2, 3, 5, 8]  
**Explanation:** The Fibonacci series up to 10 is generated as [0, 1, 1, 2, 3, 5, 8].  
*** 
    #include <iostream>
    using namespace std;

    int main()
    {
        int F1 = 0, F2 = 1, n;
        cout << "Enter the length of the Fibonacci Series: ";
        cin >> n;

        cout << F1 << " " << F2 << " ";
        for (int i = 1; i < n - 1; i++)
        {
            int F3;
            F3 = F1 + F2;
            cout << F3 << " ";
            F1 = F2;
            F2 = F3;
        }
    }
***
6. **Identifying Palindromes**  
**Difficulty:** Easy  
**Topics:** Basic Programming, String Manipulation  
**Description:** Write a program to check if a string or number is a palindrome.  
**Example:**  
**Input:** string = "radar"  
**Output:** Palindrome  
**Explanation:** "radar" reads the same backward as forward.  
***
    #include <iostream>
    #include <cstring>
    using namespace std;
    #define SIZE 100

    int main() 
    {
        char A[SIZE], B[SIZE];
        cout<<"Enter the elements: ";
        cin.getline(A, SIZE);

        int len = strlen(A);

        for(int i=0, j=len-1; i < len; i++, j--)
        {
            B[i] = A[j];
        }
        B[len] = '\0';
        cout<<B<<endl;

        bool isPalindrome = true;
        for(int i=0; i < len; i++)
        {
            if(A[i] != B[i])
            {
                isPalindrome = false;
                break;
            }
        }

        if(isPalindrome)
        {
            cout<<"Palindrome"<<endl;
        }
        else
        {
            cout<<"Not a Palindrome"<<endl;
        }
        return 0;
    }
***