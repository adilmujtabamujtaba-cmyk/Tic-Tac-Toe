import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

/**
 * Tic-Tac-Toe GUI with Minimax AI (no alpha-beta).
 * Human = 'X' (plays by clicking), AI = 'O'.
 *
 * How to run:
 * 1. Save as TicTacToeGUI.java
 * 2. javac TicTacToeGUI.java
 * 3. java TicTacToeGUI
 *
 * Features:
 * - 3x3 clickable grid implemented with JButtons
 * - Minimax AI chooses optimal moves
 * - Status label shows current state
 * - Reset button to start a new game
 * - Slight AI "thinking" delay, runs on a background thread (SwingWorker)
 */
public class TicTacToeGUI extends JFrame implements ActionListener {
    static final char HUMAN = 'X';
    static final char AI = 'O';
    static final char EMPTY = ' ';

    private final JButton[][] buttons = new JButton[3][3];
    private final char[][] board = new char[3][3];
    private final JLabel statusLabel = new JLabel("Your turn (X)");
    private final JButton resetButton = new JButton("Reset");
    private boolean gameOver = false;

    public TicTacToeGUI() {
        super("Tic-Tac-Toe (Minimax AI)");
        initializeBoardArray();
        initUI();
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setSize(400, 480);
        setResizable(false);
        setLocationRelativeTo(null);
        setVisible(true);
    }

    private void initUI() {
        setLayout(new BorderLayout(8, 8));

        // Top status panel
        statusLabel.setHorizontalAlignment(SwingConstants.CENTER);
        statusLabel.setFont(new Font(Font.SANS_SERIF, Font.BOLD, 16));
        JPanel topPanel = new JPanel(new BorderLayout());
        topPanel.add(statusLabel, BorderLayout.CENTER);
        resetButton.addActionListener(e -> resetGame());
        topPanel.add(resetButton, BorderLayout.EAST);
        add(topPanel, BorderLayout.NORTH);

        // Grid of buttons
        JPanel grid = new JPanel(new GridLayout(3, 3, 5, 5));
        grid.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));
        Font btnFont = new Font(Font.SANS_SERIF, Font.BOLD, 60);

        for (int r = 0; r < 3; r++) {
            for (int c = 0; c < 3; c++) {
                JButton btn = new JButton("");
                btn.setFont(btnFont);
                btn.setFocusPainted(false);
                btn.setActionCommand(r + "," + c);
                btn.addActionListener(this);
                buttons[r][c] = btn;
                grid.add(btn);
            }
        }
        add(grid, BorderLayout.CENTER);
    }

    private void initializeBoardArray() {
        for (int i = 0; i < 3; i++)
            for (int j = 0; j < 3; j++)
                board[i][j] = EMPTY;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        if (gameOver) return;

        String cmd = e.getActionCommand();
        if (cmd == null) return;
        String[] parts = cmd.split(",");
        int r = Integer.parseInt(parts[0]);
        int c = Integer.parseInt(parts[1]);

        if (board[r][c] != EMPTY) return; // already taken

        // Human move
        makeMove(r, c, HUMAN);
        buttons[r][c].setText(String.valueOf(HUMAN));
        buttons[r][c].setEnabled(false);

        int eval = evaluate(board);
        if (eval == -10) {
            endGame("You win! 🎉");
            return;
        }
        if (!isMovesLeft(board)) {
            endGame("It's a draw.");
            return;
        }

        // AI move: run in background to avoid UI freeze and allow small delay
        statusLabel.setText("AI is thinking...");
        setBoardEnabled(false);
        new SwingWorker<int[], Void>() {
            @Override
            protected int[] doInBackground() throws Exception {
                Thread.sleep(300); // small thinking delay
                Move best = findBestMove(board);
                return new int[]{best.row, best.col};
            }

            @Override
            protected void done() {
                try {
                    int[] rc = get();
                    int aiR = rc[0], aiC = rc[1];
                    if (aiR >= 0 && aiC >= 0) {
                        makeMove(aiR, aiC, AI);
                        buttons[aiR][aiC].setText(String.valueOf(AI));
                        buttons[aiR][aiC].setEnabled(false);
                    }
                    int evalAfter = evaluate(board);
                    if (evalAfter == 10) {
                        endGame("AI wins. Better luck next time!");
                    } else if (!isMovesLeft(board)) {
                        endGame("It's a draw.");
                    } else {
                        statusLabel.setText("Your turn (X)");
                        setBoardEnabled(true);
                    }
                } catch (Exception ex) {
                    ex.printStackTrace();
                    statusLabel.setText("Error during AI move.");
                    setBoardEnabled(true);
                }
            }
        }.execute();
    }

    private void setBoardEnabled(boolean enabled) {
        if (gameOver) enabled = false;
        for (int r = 0; r < 3; r++)
            for (int c = 0; c < 3; c++)
                if (board[r][c] == EMPTY)
                    buttons[r][c].setEnabled(enabled);
    }

    private void makeMove(int r, int c, char player) {
        board[r][c] = player;
    }

    private void endGame(String message) {
        gameOver = true;
        statusLabel.setText(message);
        // disable all buttons
        for (int r = 0; r < 3; r++)
            for (int c = 0; c < 3; c++)
                buttons[r][c].setEnabled(false);
        // Optionally show dialog
        JOptionPane.showMessageDialog(this, message, "Game Over", JOptionPane.INFORMATION_MESSAGE);
    }

    private void resetGame() {
        gameOver = false;
        initializeBoardArray();
        for (int r = 0; r < 3; r++) {
            for (int c = 0; c < 3; c++) {
                buttons[r][c].setText("");
                buttons[r][c].setEnabled(true);
            }
        }
        statusLabel.setText("Your turn (X)");
    }

    // ---------- Minimax logic ----------

    static class Move {
        int row, col;
        Move(int r, int c) { row = r; col = c; }
    }

    // Check for any moves left on the board
    static boolean isMovesLeft(char[][] b) {
        for (int i = 0; i < 3; i++)
            for (int j = 0; j < 3; j++)
                if (b[i][j] == EMPTY)
                    return true;
        return false;
    }

    // Evaluate board: +10 if AI wins, -10 if HUMAN wins, 0 otherwise
    static int evaluate(char[][] b) {
        // Rows
        for (int row = 0; row < 3; row++) {
            if (b[row][0] != EMPTY && b[row][0] == b[row][1] && b[row][1] == b[row][2]) {
                if (b[row][0] == AI) return +10;
                else if (b[row][0] == HUMAN) return -10;
            }
        }
        // Columns
        for (int col = 0; col < 3; col++) {
            if (b[0][col] != EMPTY && b[0][col] == b[1][col] && b[1][col] == b[2][col]) {
                if (b[0][col] == AI) return +10;
                else if (b[0][col] == HUMAN) return -10;
            }
        }
        // Diagonals
        if (b[0][0] != EMPTY && b[0][0] == b[1][1] && b[1][1] == b[2][2]) {
            if (b[0][0] == AI) return +10;
            else if (b[0][0] == HUMAN) return -10;
        }
        if (b[0][2] != EMPTY && b[0][2] == b[1][1] && b[1][1] == b[2][0]) {
            if (b[0][2] == AI) return +10;
            else if (b[0][2] == HUMAN) return -10;
        }
        return 0;
    }

    // Minimax algorithm, isMax true for AI's turn. Depth used to prefer faster wins / slower losses.
    static int minimax(char[][] board, int depth, boolean isMax) {
        int score = evaluate(board);

        if (score == 10) return score - depth;   // AI win
        if (score == -10) return score + depth;  // HUMAN win
        if (!isMovesLeft(board)) return 0;       // draw

        if (isMax) {
            int best = Integer.MIN_VALUE;
            for (int i = 0; i < 3; i++) {
                for (int j = 0; j < 3; j++) {
                    if (board[i][j] == EMPTY) {
                        board[i][j] = AI;
                        int val = minimax(board, depth + 1, false);
                        best = Math.max(best, val);
                        board[i][j] = EMPTY;
                    }
                }
            }
            return best;
        } else {
            int best = Integer.MAX_VALUE;
            for (int i = 0; i < 3; i++) {
                for (int j = 0; j < 3; j++) {
                    if (board[i][j] == EMPTY) {
                        board[i][j] = HUMAN;
                        int val = minimax(board, depth + 1, true);
                        best = Math.min(best, val);
                        board[i][j] = EMPTY;
                    }
                }
            }
            return best;
        }
    }

    // Find best move for AI
    static Move findBestMove(char[][] board) {
        int bestVal = Integer.MIN_VALUE;
        Move bestMove = new Move(-1, -1);

        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                if (board[i][j] == EMPTY) {
                    board[i][j] = AI;
                    int moveVal = minimax(board, 0, false);
                    board[i][j] = EMPTY;
                    if (moveVal > bestVal) {
                        bestMove.row = i;
                        bestMove.col = j;
                        bestVal = moveVal;
                    }
                }
            }
        }
        return bestMove;
    }

    // ---------- Main ----------
    public static void main(String[] args) {
        // Run the UI in the Event Dispatch Thread
        SwingUtilities.invokeLater(TicTacToeGUI::new);
    }
}
