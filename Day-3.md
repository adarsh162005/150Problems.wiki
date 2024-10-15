7. **Crafting Star Patterns**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Patterns  
**Description:** Write a program to create different star patterns (e.g., pyramid, diamond).  
**Example:**  
**Input:** patternType = "pyramid", height = 5  
**Output:**  

           *  
          ***  
         *****  
        *******  
       *********     

***
    #include <iostream>
    #include <string>
    using namespace std;

    int main()
    {
        string patternType;
        cout << "Enter Pattern Type: ";
        getline(cin, patternType);

        int height;
        cout << "Enter height: ";
        cin >> height;

        if (patternType == "pyramid" || patternType == "Pyramid")
        {
            for (int i = 1; i <= height; i++)
            {
                for (int k = i; k < height; k++)
                {
                    cout << " ";
                }

                for (int j = 1; j <= (2 * i - 1); j++)
                {
                    cout << "*";
                }
                cout << endl;
            }
        }
        else if (patternType == "diamond" || patternType == "Diamond")
        {
            for (int i = 1; i <= height; i++)
            {
                for (int k = i; k < height; k++)
                {
                    cout << " ";
                }

                for (int j = 1; j <= (2 * i - 1); j++)
                {
                    cout << "*";
                }
                cout << endl;
            }

            for (int i = height - 1; i >= 1; i--)
            {
                for (int k = height; k > i; k--)
                {
                    cout << " ";
                }

                for (int j = 1; j <= (2 * i - 1); j++)
                {
                    cout << "*";
                }
                cout << endl;
            }
        }  
        else if (patternType == "rectangle" || patternType == "Rectangle" || patternType == "square" || patternType == "Square")
        {
            int columns;
            if (patternType == "square" || patternType == "Square")
            {
                columns = height;
            }
            else
            {
                cout << "Enter no of Columns: ";
                cin >> columns;
            }

            for (int i = 1; i <= height; i++)
            {
                for (int j = 1; j <= columns; j++)
                {
                    cout << "*";
                }
                cout << endl;
            }
        }
    }
***
8. **Finding the Factorial of a Number**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Mathematical Computations  
**Description:** Write a program to compute the factorial of a given number.  
**Example:**  
**Input:** number = 5  
**Output:** 120  
**Explanation:** 5! (factorial) is 5 × 4 × 3 × 2 × 1 = 120.  
***
    #include <iostream>
    using namespace std;

    int main()
    {
        int number;
        cout << "Enter a number: ";
        cin >> number;

        int fact = 1;
        if (number == 0)
        {
            fact = 1;
        }
        else
        {
            for (int i = number; i >= 1; i--)
            {
                fact = fact * i;
            }
        }

        cout << "Factorial: " << fact << endl;
    }
***
9. **Summing Digits of a Number**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Mathematical Computations  
**Description:** Write a program to calculate the sum of digits of a number.  
**Example:**  
**Input:** number = 1234  
**Output:** 10  
**Explanation:** The sum of the digits 1 + 2 + 3 + 4 = 10.  
***
    #include <iostream>
    using namespace std;

    int main()
    {
        int numb;
        cout << "Enter a number: ";
        cin >> numb;

        int digit, sum = 0;
        while (numb != 0)
        {
            digit = numb % 10;
            sum = sum + digit;
            numb = numb / 10;
        }
        cout << "The sum of the digits = " << sum << endl;
    }
***
10. **Finding the Greatest Common Divisor (GCD)**    
**Difficulty:** Easy  
**Topics:** Basic Programming, Number Theory  
**Description:** Write a program to find the GCD of two numbers.  
**Example:**  
**Input:** a = 48, b = 18  
**Output:** 6  
**Explanation:** The GCD of 48 and 18 is 6.  
***
    #include <iostream>
    using namespace std;

    int gcd(int a, int b)
    {
        while (b != 0)
        {
            int temp = b;
            b = a % b;
            a = temp;
        }
        return a;
    }

    int main()
    {
        int x, y;
        cout << "Enter two number: ";
        cin >> x >> y;

        int result = gcd(x, y);
        cout << "GCD: " << result << endl;
    }
***
11. **Finding the Least Common Multiple (LCM)**  
**Difficulty:** Easy  
**Topics:** Basic Programming, Number Theory  
**Description:** Write a program to find the LCM of two numbers.  
**Example:**  
**Input:** a = 12, b = 15  
**Output:** 60  
**Explanation:** The LCM of 12 and 15 is 60.  
***
    #include <iostream>
    using namespace std;

    int gcd(int a, int b)
    {
        while (b != 0)
        {
            int temp = b;
            b = a % b;
            a = temp;
        }
        return a;
    }

    int lcm(int a, int b)
    {
        return (a * b) / gcd(a, b);
    }

    int main()
    {
        int x, y;
        cout << "Enter two numbers: ";
        cin >> x >> y;

        int result = lcm(x, y);
        cout << "LCM of " << x << " and " << y << " is: " << result << endl;
    }
***
12. **Counting Vowels and Consonants in a String**  
**Difficulty:** Easy  
**Topics:** Basic Programming, String Manipulation  
**Description:** Write a program to count vowels and consonants in a given string.  
**Example:**  
**Input:** string = "hello world"  
**Output:** Vowels: 3, Consonants: 7  
**Explanation:** "hello world" contains 3 vowels (e, o, o) and 7 consonants (h, l, l, w, r, l, d)  
**Hint:** Use for each loop.  
***
    #include <iostream>
    #include <string>
    using namespace std;

    int cntv(string x)
    {
        int count_vowels = 0;
        for (char a : x)
        {
            if (isalpha(a) && (a == 'a' || a == 'e' || a == 'i' || a == 'o' || a == 'u' || a == 'A' || a == 'E' || a == 'I' || a == 'O' || a == 'U') && (a != ' '))
            {
                count_vowels++;
            }
        }
        return count_vowels;
    }

    int cntc(string x)
    {
        int count_const = 0;
        for (char a : x)
        {
            if (isalpha(a) && (!(a == 'a' || a == 'e' || a == 'i' || a == 'o' || a == 'u' || a == 'A' || a == 'E' || a == 'I' || a == 'O' || a == 'U')) && (a != ' '))
            {
                count_const++;
            }
        }
        return count_const;
    }

    int main()
    {
        string s1;
        cout << "Enter a string: ";
        getline(cin, s1);

        int vowels = cntv(s1);
        int consonants = cntc(s1);

        cout << "Vowels: " << vowels << " " << "Consonants: " << consonants << endl;
    }
***