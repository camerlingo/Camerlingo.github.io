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

public class Battleship {
    public static void main(String[] args) {
        Scanner scan = new Scanner(System.in);
        int[][] board = new int[5][5];
        int hits = 0;

        // Place 3 ships
        for (int i = 0; i < 3; i++) {
            int r = (int)(Math.random() * 5);
            int c = (int)(Math.random() * 5);

            if (board[r][c] == 0)
                board[r][c] = 1;
            else
                i--;
        }

        System.out.println("Welcome to Battleship!");

        // Guess ship locations
        for (int i = 0; i < 10 && hits < 3; i++) {
            System.out.print("Enter row and column (0-4): ");
            int r = scan.nextInt();
            int c = scan.nextInt();

            if (board[r][c] == 1) {
                System.out.println("Hit!");
                board[r][c] = 0;
                hits++;
            } else {
                System.out.println("Miss!");
            }

            System.out.println("Ships hit: " + hits);
            System.out.println("Attempts left: " + (9 - i));
        }

        if (hits == 3)
            System.out.println("You win!");
        else
            System.out.println("You lose!");

        scan.close();
    }
}
`
