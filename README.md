DFA String Acceptance Checker

Course: CST4L (5758) — 2025–2026 1st Sem, 2nd Term
Activity: Lab Activity #1
Objective: Implement a DFA that accepts binary strings ending with 01

DFA Description

States:

q0 → Start state

q1 → Last symbol read was 0

q2 → Last two symbols read were 01 (Accepting state)

Alphabet: {0, 1}

Accepting Condition: The string is accepted if it ends in “01



Here's the xample code:


        System.out.print("Enter a binary string: ");
        String str = input.nextLine();

        String state = "q0"; // Start state

        for (int i = 0; i < str.length(); i++) {
            char symbol = str.charAt(i);

            if (symbol != '0' && symbol != '1') {
                System.out.println("Invalid input! Only 0 and 1 are allowed.");
                return;
            }

            switch (state) {
                case "q0":
                    if (symbol == '0') state = "q1";
                    else state = "q0";
                    break;
                case "q1":
                    if (symbol == '0') state = "q1";
                    else state = "q2";
                    break;
                case "q2":
                    if (symbol == '0') state = "q1";
                    else state = "q0";
                    break;
            }
        }

        if (state.equals("q2"))
            System.out.println("Output: Accepted");
        else
            System.out.println("Output: Rejected");
    }
}



The program starts at state q0.

It reads each symbol (0 or 1) and moves between states according to the transition table.

After reading the entire string, if the DFA ends at state q2, the string is Accepted; otherwise, be Rejected.


---

 Lab Activity #2 — NFA Simulation (Multiple Next States)
Create a Java program that simulates an NFA that accepts strings containing **“ab”** as a substring.

The NFA uses 3 states:
- q0 = start
- q1 = after reading 'a'
- q2 = accepting (after reading "ab")

If the input reaches q2 → **Accepted**, otherwise **Rejected**.

Xample Code
import java.util.*;


        System.out.print("Enter a string: ");
        String str = input.nextLine();
        
        Set<String> currentStates = new HashSet<>();
        currentStates.add("q0");
        for (int i = 0; i < str.length(); i++) {
            char symbol = str.charAt(i);
            Set<String> nextStates = new HashSet<>();
            
            for (String state : currentStates) {
                if (state.equals("q0")) {
                    if (symbol == 'a') {
                      
                      
                        nextStates.add("q0");
                        nextStates.add("q1");
                    } else if (symbol == 'b') {
                     
                        nextStates.add("q0");
                    }
                } else if (state.equals("q1")) {
                    if (symbol == 'b') {
                      
                        nextStates.add("q2");
                    }
                } else if (state.equals("q2")) {
               -
                    nextStates.add("q2");
                }
            }
            currentStates = nextStates;
        }

        // check if accept state is reached
        if (currentStates.contains("q2")) {
            System.out.println("Output: Accepted");
        } else {
            System.out.println("Output: Rejected");
        }
    }

DFA_StringAcceptance.java.docx (This was my output or example for LabAct2)
Disclaimer: I made this with the help of YouTube and Chat GPT
