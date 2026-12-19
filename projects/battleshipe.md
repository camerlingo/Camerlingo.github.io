---
layout: project
type: project
image: img/BattleShip.webp
title: "Battleship"
date: 2023
published: true
labels:
  - Game
  - Java
summary: "A text game that I developed in highschool for AP Computer Science A."
---

<img class="img-fluid" src="../img/BattleShip.webp">

This Battleship game is a simple project that I made during high school as one of my assignments for AP Computer Science A. I remember having a difficult time getting the code to work properly without running into errors. At the time, I was still learning the fundamentals of programming, and putting everything I had learned together into a functioning game was a challenging experience. I spent a lot of time trying to understand what was wrong with my code, fixing errors, and making sure the game worked as intended. Although this is a relatively simple game and might be considered a beginner-level project, it holds a special meaning to me because it was what started my journey into computer science. The satisfaction of finally getting my code to work made me realize how rewarding programming could be. It also helped me develop my problem-solving skills, patience, and interest in learning more about software development. Looking back at this project allows me to see how much I have grown as a programmer since high school and reminds me of where my passion for computer science first began.

Here is the code
`
import java.util.Scanner;
import java.util.Random;

public class Battleship {

    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        Random random = new Random();

        char[][] board = new char[5][5];
        boolean[][] ships = new boolean[5][5];

        int hits = 0;
        int attempts = 10;
        int shipsPlaced = 0;

        // Fill the board with empty spaces
        for (int row = 0; row < 5; row++) {
            for (int col = 0; col < 5; col++) {
                board[row][col] = '-';
            }
        }

        // Randomly place three ships
        while (shipsPlaced < 3) {
            int row = random.nextInt(5);
            int col = random.nextInt(5);

            if (!ships[row][col]) {
                ships[row][col] = true;
                shipsPlaced++;
            }
        }

        System.out.println("Welcome to Battleship!");
        System.out.println("Find all 3 ships in 10 attempts.");

        // Main game loop
        while (attempts > 0 && hits < 3) {

            printBoard(board);

            System.out.println("Attempts left: " + attempts);
            System.out.println("Ships hit: " + hits + "/3");

            System.out.print("Enter a row (0-4): ");
            int row = input.nextInt();

            System.out.print("Enter a column (0-4): ");
            int col = input.nextInt();

            // Check if the coordinates are valid
            if (row < 0 || row >= 5 || col < 0 || col >= 5) {
                System.out.println("Invalid coordinates!");
            }

            // Check if the player already guessed this spot
            else if (board[row][col] != '-') {
                System.out.println("You already guessed here!");
            }

            // Check if the player hit a ship
            else if (ships[row][col]) {
                System.out.println("Hit!");
                board[row][col] = 'X';
                hits++;
                attempts--;
            }

            // The player missed
            else {
                System.out.println("Miss!");
                board[row][col] = 'O';
                attempts--;
            }

            System.out.println();
        }

        printBoard(board);

        // Check if the player won
        if (hits == 3) {
            System.out.println("You win!");
            System.out.println("You found all the ships!");
        } else {
            System.out.println("Game over!");
            System.out.println("You ran out of attempts.");
        }

        input.close();
    }

    // Method that displays the board
    public static void printBoard(char[][] board) {
        System.out.println("  0 1 2 3 4");

        for (int row = 0; row < board.length; row++) {
            System.out.print(row + " ");

            for (int col = 0; col < board[row].length; col++) {
                System.out.print(board[row][col] + " ");
            }

            System.out.println();
        }
    }
}
`
