# Random Password Generator

## Project Description

This project is a Random Password Generator developed using C++. The main purpose of this application is to generate strong and random passwords based on the length provided by the user.

The program allows the user to enter the desired password length and then automatically generates a password containing a combination of uppercase letters, lowercase letters, numbers, and special characters. This helps create secure passwords that are difficult to guess and can be used for various online accounts and applications.

## Features

* Generates random passwords of user-defined length.
* Includes:

  * Uppercase letters (A-Z)
  * Lowercase letters (a-z)
  * Numbers (0-9)
  * Special characters (!, @, #, $, %, etc.)
* Simple and easy-to-use console interface.
* Validates user input to ensure a valid password length is entered.
* Produces a different password each time the program runs.

## Technologies Used

* C++
* Standard Template Library (STL)
* Random Number Generation (`random_device`, `mt19937`)
* Strings and Loops

---

## How the Program Works

1. The program asks the user to enter the desired password length.
2. A character set containing letters, digits, and special symbols is created.
3. A random number generator selects characters from this set.
4. The selected characters are combined to form a password of the specified length.
5. The generated password is displayed on the screen.


## Example Output

************************************
      Random Password Generator
************************************

Enter desired password length: 12

Generated Password: A#7mP$2xK!9q

## Concepts Learned

Through this project, I learned:

* String manipulation in C++
* Random number generation using modern C++ libraries
* Function implementation
* Input validation
* Working with loops and character sets
* Building simple utility applications

## Applications

Random password generators are commonly used for:

* Creating secure account passwords
* Improving online security
* Generating temporary credentials
* Password management systems

## Conclusion

This project demonstrates how C++ can be used to generate secure random passwords efficiently. It helped me understand random number generation, string handling, and user input validation while developing a practical application that can be used in real-world scenarios.
