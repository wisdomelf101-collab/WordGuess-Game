# WordGuess! Roadmap

A word-guessing game that runs in a browser using only HTML, CSS, and JavaScript.

**Goal:** The game picks a secret word. The player guesses until they get it, and the game gives feedback after every guess.

**Must-have features for the first version**
1. The guessing loop: pick a secret word, take a guess, repeat until the player wins
2. Feedback on which letters are in the word
3. Feedback on which letters are in the correct position

**Optional features:** a longer/shorter hint, a list of letters that are not in the word, a "that's not a word" check

---

## Milestone 1: Smallest working version
- [x] `index.html` opens in a browser
- [x] One fixed secret word
- [x] Text box and a Guess button
- [x] A message when the guess is correct

**How to test**
1. Open `index.html` in a browser.
2. Type a wrong word and click Guess. You should see that it is not correct.
3. Type the secret word and click Guess. You should see a win message.

## Milestone 2: Letter feedback
- [x] Show which letters of the guess are in the secret word
- [x] Keep a list of past guesses on the page

**How to test**
1. Guess a word that shares some letters with the secret word.
2. The page should show which letters are in the word.
3. Make several guesses. They should all stay listed on the page.

## Milestone 3: Position feedback
- [x] Show which letters are in the correct position
- [x] Handle repeated letters in a consistent way

**How to test**
1. Guess a word with a letter in the right spot. It should be marked as correct position.
2. Guess a word with a right letter in the wrong spot. It should be marked as in the word only.
3. Guess a word with a repeated letter. Only as many copies as the secret word has should be marked.

## Milestone 4: Replay and polish
- [x] Pick the secret word at random from a list
- [x] "Play again" button
- [x] Basic styling
- [x] Handle empty guesses

**How to test**
1. Click Guess with an empty box. You should get a message, not a crash.
2. Win a round, then click Play again. A new secret word should be chosen.
3. Play a few rounds. The secret word should change.

---

## Added after the roadmap
- [x] Enter key submits a guess (and starts a new round after a win)
- [x] Colored letter tiles (green, yellow, grey)
- [x] Newest guess shown first
- [x] Longer / shorter / same length hint under each guess
- [x] "Letters in the word" and "Letters not in the word" panels
- [x] Repeated-letter rule: a letter is only colored as many times as it appears in the secret word
- [x] Renamed to WordGuess! with a brown and green forest theme
- [ ] "That's not a word" check (postponed)
