# Ex.No:3(C) ABSTRACTION

## QUESTION:
Write a Java program to implement Abstraction using an abstract class to calculate the final score for different types of games (Arcade Game and Puzzle Game).

## AIM:
To write a Java program to implement Abstraction using an abstract class and inheritance to calculate the final score for different types of games such as Arcade Game and Puzzle Game.
## PROCEDURE:
1. Start the program and import the java.util.* package.
2. Create an abstract class GameScore with an abstract method finalScore().
3. Create a subclass ArcadeGame that extends GameScore and calculates the score using the formula: base + (level × 100).
4. Create another subclass PuzzleGame that extends GameScore.
5. If attempts ≤ 3, calculate the score using 1000 - (attempts × 100). Otherwise, assign a score of 500.
6. Get the user input for the game type and the required values using the Scanner class.
7. Create the appropriate game object based on the user's choice.
8. Call the finalScore() method to calculate and display the final score.
9. Stop the program.




## PROGRAM:
 ```
/*
Program to implement a Abstraction using Java
Developed by: MAHA SHREE M
RegisterNumber: 212224110035 
*/
```

## SOURCE CODE:
```
import java.util.*;

abstract class GameScore {
    abstract int finalScore();
}

class ArcadeGame extends GameScore {
    int base, level;
    ArcadeGame(int base, int level) {
        this.base = base;
        this.level = level;
    }
    int finalScore() {
        return base + (level * 100);
    }
}

class PuzzleGame extends GameScore {
    int attempts;
    PuzzleGame(int attempts) {
        this.attempts = attempts;
    }
    int finalScore() {
        if (attempts <= 3)
            return 1000 - (attempts * 100);
        else
            return 500;
    }
}

public class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int type = sc.nextInt();
        if (type == 1) {
            int base = sc.nextInt();
            int level = sc.nextInt();
            ArcadeGame game = new ArcadeGame(base, level);
            System.out.println(game.finalScore());
        } else if (type == 2) {
            int attempts = sc.nextInt();
            PuzzleGame game = new PuzzleGame(attempts);
            System.out.println(game.finalScore());
        }
    }
}
```

## OUTPUT:
<img width="1147" height="386" alt="image" src="https://github.com/user-attachments/assets/4447ae81-3e1b-46a2-91a4-e2ad7316e6a6" />

## RESULT:
The program successfully demonstrates abstraction and inheritance by computing the final score for different game types using subclass-specific logic.
