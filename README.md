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



Here's the xampe code:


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



