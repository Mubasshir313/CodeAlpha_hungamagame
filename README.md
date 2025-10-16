# CodeAlpha_hungamagame
This is a simple text-based Hangman game built using Python. The player attempts to guess a randomly selected word one letter at a time. The game provides feedback on correct and incorrect guesses and ends when the word is fully guessed or the player exceeds the maximum number of incorrect attempts.

Here is the code gor this project.

import random

# Predefined list of words
word_list = ["apple", "banana", "grapes", "orange", "peach",'mubasshir']
chosen_word = random.choice(word_list)

# Game setup
guessed_letters = []
incorrect_guesses = 0
max_attempts = 6
display_word = ["_" for _ in chosen_word]

print("Welcome to Hangman!")
print("Guess the word, one letter at a time.")
print("You have 6 incorrect guesses allowed.\n")

# Game loop
while incorrect_guesses < max_attempts and "_" in display_word:
    print("Word:", " ".join(display_word))
    guess = input("Enter a letter: ").lower()

    if not guess.isalpha() or len(guess) != 1:
        print("Please enter a single alphabetic character.\n")
        continue

    if guess in guessed_letters:
        print("You've already guessed that letter.\n")
        continue

    guessed_letters.append(guess)

    if guess in chosen_word:
        for i in range(len(chosen_word)):
            if chosen_word[i] == guess:
                display_word[i] = guess
        print("Correct!\n")
    else:
        incorrect_guesses += 1
        print(f"Incorrect! You have {max_attempts - incorrect_guesses} guesses left.\n")

# Game result
if "_" not in display_word:
    print("Congratulations! You guessed the word:", chosen_word)
else:
    print("Game over! The word was:", chosen_word)
