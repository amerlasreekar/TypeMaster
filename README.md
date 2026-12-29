import javax.swing.*;
import javax.swing.border.EmptyBorder;
import java.awt.*;
import java.awt.event.*;

public class TypeMaster extends JFrame {

    private static final int TEST_DURATION = 60;

    private final String passage =
        "Practice makes progress. Accuracy and consistency are "
      + "important parts of effective typing. Keep your fingers "
      + "relaxed and focus on entering each character correctly.";

    private JTextArea typingArea;
    private JLabel timerLabel;
    private JLabel statusLabel;
    private JButton startButton;
    private JButton finishButton;
    private JButton resetButton;

    private Timer countdownTimer;
    private int remainingSeconds = TEST_DURATION;
    private long startTime;
    private boolean testRunning = false;

    public TypeMaster() {
        setTitle("TYPE MASTER - Typing Speed Evaluation");
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setSize(850, 600);
        setLocationRelativeTo(null);
        setResizable(false);

        createInterface();
        createTimer();
        setInitialState();
    }

    private void createInterface() {
        JPanel mainPanel = new JPanel(new BorderLayout(12, 12));
        mainPanel.setBorder(new EmptyBorder(22, 28, 22, 28));
        mainPanel.setBackground(new Color(240, 244, 248));
        setContentPane(mainPanel);

        JLabel titleLabel = new JLabel("TYPE MASTER", SwingConstants.CENTER);
        titleLabel.setFont(new Font("Arial", Font.BOLD, 30));
        titleLabel.setForeground(new Color(25, 65, 115));

        JLabel subtitleLabel = new JLabel(
            "Interactive Typing Speed Evaluation System",
            SwingConstants.CENTER
        );
        subtitleLabel.setFont(new Font("Arial", Font.PLAIN, 16));

        JPanel headingPanel = new JPanel(new GridLayout(2, 1, 4, 4));
        headingPanel.setOpaque(false);
        headingPanel.add(titleLabel);
        headingPanel.add(subtitleLabel);
        mainPanel.add(headingPanel, BorderLayout.NORTH);

        JPanel centerPanel = new JPanel();
        centerPanel.setLayout(new BoxLayout(centerPanel, BoxLayout.Y_AXIS));
        centerPanel.setOpaque(false);

        JLabel instructionLabel = new JLabel(
            "Type the passage below as accurately as possible:"
        );
        instructionLabel.setFont(new Font("Arial", Font.BOLD, 15));
        instructionLabel.setAlignmentX(Component.LEFT_ALIGNMENT);

        JTextArea passageArea = new JTextArea(passage);
        passageArea.setFont(new Font("Arial", Font.PLAIN, 17));
        passageArea.setLineWrap(true);
        passageArea.setWrapStyleWord(true);
        passageArea.setEditable(false);
        passageArea.setBackground(new Color(225, 235, 247));
        passageArea.setBorder(new EmptyBorder(14, 14, 14, 14));
        passageArea.setRows(4);

        JScrollPane passageScroll = new JScrollPane(passageArea);
        passageScroll.setAlignmentX(Component.LEFT_ALIGNMENT);
        passageScroll.setPreferredSize(new Dimension(780, 125));
        passageScroll.setMaximumSize(new Dimension(Integer.MAX_VALUE, 125));

        JLabel typingLabel = new JLabel("Your typing area:");
        typingLabel.setFont(new Font("Arial", Font.BOLD, 15));
        typingLabel.setAlignmentX(Component.LEFT_ALIGNMENT);

        typingArea = new JTextArea(6, 50);
        typingArea.setFont(new Font("Arial", Font.PLAIN, 17));
        typingArea.setLineWrap(true);
        typingArea.setWrapStyleWord(true);
        typingArea.setBorder(new EmptyBorder(10, 10, 10, 10));

        JScrollPane typingScroll = new JScrollPane(typingArea);
        typingScroll.setAlignmentX(Component.LEFT_ALIGNMENT);
        typingScroll.setPreferredSize(new Dimension(780, 180));
        typingScroll.setMaximumSize(new Dimension(Integer.MAX_VALUE, 180));

        timerLabel = new JLabel("Time Remaining: 60 seconds");
        timerLabel.setFont(new Font("Arial", Font.BOLD, 18));
        timerLabel.setForeground(new Color(180, 55, 45));
        timerLabel.setAlignmentX(Component.CENTER_ALIGNMENT);

        statusLabel = new JLabel("Press Start Test to begin.");
        statusLabel.setFont(new Font("Arial", Font.PLAIN, 13));
        statusLabel.setAlignmentX(Component.CENTER_ALIGNMENT);

        centerPanel.add(instructionLabel);
        centerPanel.add(Box.createVerticalStrut(8));
        centerPanel.add(passageScroll);
        centerPanel.add(Box.createVerticalStrut(18));
        centerPanel.add(typingLabel);
        centerPanel.add(Box.createVerticalStrut(8));
        centerPanel.add(typingScroll);
        centerPanel.add(Box.createVerticalStrut(15));
        centerPanel.add(timerLabel);
        centerPanel.add(Box.createVerticalStrut(8));
        centerPanel.add(statusLabel);

        mainPanel.add(centerPanel, BorderLayout.CENTER);

        startButton = new JButton("Start Test");
        finishButton = new JButton("Finish Test");
        resetButton = new JButton("Reset");

        startButton.addActionListener(e -> startTest());
        finishButton.addActionListener(e -> finishTest());
        resetButton.addActionListener(e -> resetTest());

        JPanel buttonPanel = new JPanel(new FlowLayout(FlowLayout.CENTER, 15, 5));
        buttonPanel.setOpaque(false);
        buttonPanel.add(startButton);
        buttonPanel.add(finishButton);
        buttonPanel.add(resetButton);

        mainPanel.add(buttonPanel, BorderLayout.SOUTH);
    }

    private void createTimer() {
        countdownTimer = new Timer(1000, e -> {
            remainingSeconds--;
            timerLabel.setText(
                "Time Remaining: " + remainingSeconds + " seconds"
            );

            if (remainingSeconds <= 0) {
                finishTest();
            }
        });
    }

    private void setInitialState() {
        typingArea.setEnabled(false);
        finishButton.setEnabled(false);
        startButton.setEnabled(true);
        timerLabel.setText("Time Remaining: " + TEST_DURATION + " seconds");
    }

    private void startTest() {
        if (testRunning) {
            return;
        }

        typingArea.setText("");
        typingArea.setEnabled(true);
        typingArea.requestFocusInWindow();

        remainingSeconds = TEST_DURATION;
        startTime = System.currentTimeMillis();
        testRunning = true;

        timerLabel.setText(
            "Time Remaining: " + remainingSeconds + " seconds"
        );
        statusLabel.setText("Test is running. Type the passage now.");

        startButton.setEnabled(false);
        finishButton.setEnabled(true);

        countdownTimer.start();
    }

    private void finishTest() {
        if (!testRunning) {
            return;
        }

        countdownTimer.stop();
        testRunning = false;
        typingArea.setEnabled(false);
        finishButton.setEnabled(false);
        startButton.setEnabled(false);

        long elapsedMillis = System.currentTimeMillis() - startTime;
        double elapsedMinutes = Math.max(elapsedMillis / 60000.0,
                                         1.0 / 60.0);

        String typedText = typingArea.getText();
        int correctCharacters = 0;
        int comparisonLength = Math.min(typedText.length(),
                                        passage.length());

        for (int i = 0; i < comparisonLength; i++) {
            if (typedText.charAt(i) == passage.charAt(i)) {
                correctCharacters++;
            }
        }

        int totalTypedCharacters = typedText.length();
        int errors = totalTypedCharacters - correctCharacters;

        double wpm = (totalTypedCharacters / 5.0) / elapsedMinutes;
        double accuracy = 0.0;

        if (totalTypedCharacters > 0) {
            accuracy = (correctCharacters * 100.0)
                     / totalTypedCharacters;
        }

        String result =
            "TEST COMPLETED\n\n"
          + "Time used: " + String.format("%.1f", elapsedMillis / 1000.0)
          + " seconds\n"
          + "Typing Speed: " + String.format("%.2f", wpm) + " WPM\n"
          + "Accuracy: " + String.format("%.2f", accuracy) + "%\n"
          + "Errors: " + errors + "\n"
          + "Characters Typed: " + totalTypedCharacters;

        statusLabel.setText("Test completed. Select Reset to try again.");
        JOptionPane.showMessageDialog(
            this, result, "TYPE MASTER - Result",
            JOptionPane.INFORMATION_MESSAGE
        );
    }

    private void resetTest() {
        if (countdownTimer != null) {
            countdownTimer.stop();
        }

        testRunning = false;
        remainingSeconds = TEST_DURATION;
        typingArea.setText("");
        typingArea.setEnabled(false);

        timerLabel.setText(
            "Time Remaining: " + TEST_DURATION + " seconds"
        );
        statusLabel.setText("Press Start Test to begin.");

        startButton.setEnabled(true);
        finishButton.setEnabled(false);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            TypeMaster application = new TypeMaster();
            application.setVisible(true);
        });
    }
}

