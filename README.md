🧩 Sudoku Solver

A fast and efficient Sudoku Solver built using Backtracking (DFS approach).
This project solves any valid 9x9 Sudoku puzzle and displays the completed board.

🚀 Features

✅ Solves standard 9x9 Sudoku puzzles

✅ Uses optimized Backtracking algorithm

✅ Validates row, column, and 3x3 subgrid constraints

✅ Clean and modular code structure

✅ Easy to integrate into web or desktop applications

🧠 Algorithm Used

This solver uses the Backtracking algorithm:

Find an empty cell (. or 0)

Try numbers from 1 to 9

Check if placing the number is valid:

Not present in the same row

Not present in the same column

Not present in the 3×3 subgrid

Recursively solve the rest of the board

If no number works, backtrack

Time Complexity

Worst Case: O(9^(n²))

Practical performance is much faster due to pruning.

📂 Project Structure
Sudoku-Solver/
│
├── src/
│   ├── Solution.java        # Core solving logic
│   ├── Main.java            # Entry point (if applicable)
│
├── sudoku.js                # (If Web Version)
├── index.html               # UI file
├── style.css                # Styling
│
└── README.md
🛠️ Installation & Usage
🔹 Java Version

Clone the repository:

git clone https://github.com/your-username/sudoku-solver.git

Compile:

javac Main.java

Run:

java Main
🔹 Web Version (If Applicable)

Open index.html in your browser

Enter the Sudoku puzzle

Click Solve

View the completed board instantly

📌 Example Input
5 3 . . 7 . . . .
6 . . 1 9 5 . . .
. 9 8 . . . . 6 .
8 . . . 6 . . . 3
4 . . 8 . 3 . . 1
7 . . . 2 . . . 6
. 6 . . . . 2 8 .
. . . 4 1 9 . . 5
. . . . 8 . . 7 9
✅ Output
5 3 4 6 7 8 9 1 2
6 7 2 1 9 5 3 4 8
1 9 8 3 4 2 5 6 7
8 5 9 7 6 1 4 2 3
4 2 6 8 5 3 7 9 1
7 1 3 9 2 4 8 5 6
9 6 1 5 3 7 2 8 4
2 8 7 4 1 9 6 3 5
3 4 5 2 8 6 1 7 9
🔍 Code Snippet (Core Logic)
boolean solve(char[][] board) {
    for(int r = 0; r < 9; r++) {
        for(int c = 0; c < 9; c++) {
            if(board[r][c] == '.') {
                for(char num = '1'; num <= '9'; num++) {
                    if(isSafe(board, r, c, num)) {
                        board[r][c] = num;
                        if(solve(board)) return true;
                        board[r][c] = '.';
                    }
                }
                return false;
            }
        }
    }
    return true;
}
📈 Future Improvements

Add difficulty levels

Add Sudoku puzzle generator

Add solving visualization (step-by-step animation)

Optimize using bitmasking for faster performance

🤝 Contributing

Contributions are welcome!

Fork the repository

Create your feature branch

Commit changes

Open a Pull Request
