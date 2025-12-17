# Project-3
Ludo game 

#include <stdio.h> #include <stdlib.h> #include <time.h>

/* SIMPLE LUDO GAME (Console Version)

2 Players

Each player has 1 token

First to reach position 100 wins

Dice values: 1 to 6 */


int rollDice() { return (rand() % 6) + 1; }

int main() { int player1 = 0, player2 = 0; int dice; int turn = 1;

srand(time(NULL));

printf("===== SIMPLE LUDO GAME =====\n");
printf("First player to reach 100 wins!\n\n");

while (player1 < 100 && player2 < 100) {
    if (turn == 1) {
        printf("Player 1 turn. Press Enter to roll dice...");
        getchar();
        dice = rollDice();
        printf("Player 1 rolled: %d\n", dice);

        if (player1 + dice <= 100) {
            player1 += dice;
        }
        printf("Player 1 position: %d\n\n", player1);
        turn = 2;
    } else {
        printf("Player 2 turn. Press Enter to roll dice...");
        getchar();
        dice = rollDice();
        printf("Player 2 rolled: %d\n", dice);

        if (player2 + dice <= 100) {
            player2 += dice;
        }
        printf("Player 2 position: %d\n\n", player2);
        turn = 1;
    }
}

if (player1 == 100) {
    printf("\nPlayer 1 WINS! 🎉\n");
} else {
    printf("\nPlayer 2 WINS! 🎉\n");
}

return 0;

}
