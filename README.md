# Lab-6
TASK 1:
#include <iostream>
using namespace std;

int main() {
    int num1, num2, num3;

    cout << "Enter the first number: ";
    cin >> num1;
    cout << "Enter the second number: ";
    cin >> num2;
    cout << "Enter the third number: ";
    cin >> num3;

    int smallest, middle, largest;

    
    if (num1 <= num2 && num1 <= num3) {
        smallest = num1;
        if (num2 <= num3) {
            middle = num2;
            largest = num3;
        } else {
            middle = num3;
            largest = num2;
        }
    } else if (num2 <= num1 && num2 <= num3) {
        smallest = num2;
        if (num1 <= num3) {
            middle = num1;
            largest = num3;
        } else {
            middle = num3;
            largest = num1;
        }
    } else {
        smallest = num3;
        if (num1 <= num2) {
            middle = num1;
            largest = num2;
        } else {
            middle = num2;
            largest = num1;
        }
    }

    cout << "Numbers in ascending order: "
         << smallest << ", " << middle << ", " << largest << endl;

    return 0;
}
TASK 2:
Output= 7
TASK 3 :
OUTPUT=Write output here:

50 100
50 100
TASK 4 :
Write output here:
Output = 3
TASK 5:
}
Q5: Evaluate the following: CLO1, CLO2
Sr	Expression	Result
A	6 <= 6) && (5 < 3)	false
B	(6 <= 6) || (5 < 3)	true
C	(5 != 6)	true
D	(5 < 3) && (6 <= 6) || (5 !=6)	true
E	(5 < 3) && ((6 <= 6) || (5 !=6))	false
F	!((5 < 3) && ((6 <= 6) || (5 !=6)))	true
G	!(12 > 25) && !(18 < 17)	tru
TASK 6 :
IF AND ELSE CASE:
Write code in if else if and switch case. 
#if else if code here
#include <iostream
using namespace std;

int main() {
    int choice;
    double time, distance;
    const double CARBON_DIOXIDE = 258.0;
    const double AIR = 331.5;
    const double HELIUM = 972.0;
    const double HYDROGEN = 1270.0;

    cout << "Select a gas to calculate sound distance:\n";
    cout << "1. Carbon Dioxide\n";
    cout << "2. Air\n";
    cout << "3. Helium\n";
    cout << "4. Hydrogen\n";
    cout << "Enter your choice (1–4): ";
    cin >> choice;


    if (choice < 1 || choice > 4) {
        cout << "Invalid choice. Please run the program again and select between 1 and 4.\n";
        return 0;
    }

    cout << "Enter the time (in seconds, between 0 and 30): ";
    cin >> time;


    if (time < 0 || time > 30) {
        cout << "Invalid time. Time must be between 0 and 30 seconds.\n";
        return 0;
    }

    cout << fixed << setprecision(2);

    // Calculate distance based on selected gas
    if (choice == 1) {
        distance = CARBON_DIOXIDE * time;
        cout << "Gas: Carbon        distance = AIR * time;
 Dioxide\n";
    }
    else if (choice == 2) {
        cout << "Gas: Air\n";
    }
    else if (choice == 3) {
        distance = HELIUM * time;
        cout << "Gas: Helium\n";
    }
    else {
        distance = HYDROGEN * time;
        cout << "Gas: Hydrogen\n";
    }

    cout << "Distance traveled by sound: " << distance << " meters\n";

    return 0;
}
SWITCH CASE:
switch case code here
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    int choice;
    double time, distance;
    const double CARBON_DIOXIDE = 258.0;
    const double AIR = 331.5;
    const double HELIUM = 972.0;
    const double HYDROGEN = 1270.0;

    cout << "Select a gas to calculate sound distance:\n";
    cout << "1. Carbon Dioxide\n";
    cout << "2. Air\n";
    cout << "3. Helium\n";
    cout << "4. Hydrogen\n";
    cout << "Enter your choice (1–4): ";
    cin >> choice;

   
    if (choice < 1 || choice > 4) {
        cout << "Invalid choice. Please run the program again and select between 1 and 4.\n";
        return 0;
    }

    cout << "Enter the time (in seconds, between 0 and 30): ";
    cin >> time;

  	
    if (time < 0 || time > 30) {
        cout << "Invalid time. Time must be between 0 and 30 seconds.\n";
        return 0;
    }

    cout << fixed << setprecision(2);


    switch (choice) {
        case 1:
            distance = CARBON_DIOXIDE * time;
            cout << "Gas: Carbon Dioxide\n";
            break;
        case 2:
            distance = AIR * time;
            cout << "Gas: Air\n";
            break;
        case 3:
            distance = HELIUM * time;
            cout << "Gas: Helium\n";
            break;
        case 4:
            distance = HYDROGEN * time;
            cout << "Gas: Hydrogen\n";
            break;
    }

    cout << "Distance traveled by sound: " << distance << " meters\n";

    return 0;
}

TASK 7:
#solution code in if else if:
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    int choice;
    double distance, time;
    const double air = 1100, water = 4900, steel = 16400;
    cout << "Speed of Sound Calculator\n";
    cout << "1. Air\n";
    cout << "2. Water\n";
    cout << "3. Steel\n";
    cout << "Enter your choice (1-3): ";
    cin >> choice;
    if (choice >= 1 && choice <= 3) {
        cout << "Enter distance (feet): ";
        cin >> distance;

        if (distance < 0) {
            cout << "Error: Distance cannot be negative.";
            return 0;
        }
        if (choice == 1)
            time = distance / air;
        else if (choice == 2)
            time = distance / water;
        else
            time = distance / steel;
        cout << fixed << setprecision(4);
        cout << "Time taken: " << time << " seconds\n";
    }
    else {
        cout << "Invalid input! Please choose 1, 2, or 3.";
    }
    return 0;
}

TASK 8:
#code here
#include <iostream>
using namespace std;

int main() {
    double a, b, c;

    // CLO1: Input
    cout << "Enter first number (a): ";
    cin >> a;
    cout << "Enter second number (b): ";
    cin >> b;
    cout << "Enter third number (c): ";
    cin >> c;

    // CLO2: Logic - strictly following flowchart
    if (a > b) {
        if (a > c) {
            cout << "a is the largest number." << endl;
        }
        else {
            cout << "c is the largest number." << endl;
        }
    }
    else {
        if (b > c) {
            cout << "b is the largest number." << endl;
        }
        else {
            cout << "c is the largest number." << endl;
        }
    }

    return 0;
}














