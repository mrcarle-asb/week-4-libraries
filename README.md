# Week 4: Libraries

This week you'll complete 6 problems that use **libraries** — pre-written Python code that you `import` into your own programs. Some libraries come with Python (`random`, `sys`, `statistics`); others you have to install with `pip` (`emoji`, `pyfiglet`, `inflect`, `requests`).

## Learning Resources

Don't know about libraries yet? CS50 has you covered:

### Full Lecture (~1.5 hours)
**Watch the complete Week 4 lecture:**
https://cs50.harvard.edu/python/weeks/4/

### Read the Notes
**Skim the prepared notes if you prefer reading:**
https://cs50.harvard.edu/python/notes/4/

### Short Videos (5-10 minutes each)
**Watch specific topics:**
- **Modules:** https://cs50.harvard.edu/python/shorts/modules/
- **Command-Line Arguments:** https://cs50.harvard.edu/python/shorts/command_line_arguments/
- **APIs:** https://cs50.harvard.edu/python/shorts/apis/

### Jump Right In
**Or just figure stuff out as you go!** The problem descriptions will guide you.

---

## Assignment Overview

Complete **ALL** of the following problems from CS50P Week 4:

1. **Emojize** — turn `:thumbs_up:` into 👍 using the `emoji` library
2. **Frank, Ian and Glen's Letters** — make ASCII art with `pyfiglet` and command-line args
3. **Adieu, Adieu** — collect names and print them with proper Oxford-comma grammar using `inflect`
4. **Guessing Game** — "Too small / Too large / Just right" with the `random` library
5. **Little Professor** — generate 10 math problems with `random`, give 3 tries each, show the score
6. **Bitcoin Price Index** — query a live API with `requests` and print the current price

---

## The Big Idea This Week: `import`

Up to now, you've written every line of code yourself. This week you learn to **stand on the shoulders of giants** — use code other people have already written and shared.

Here's the pattern:
```python
import random

number = random.randint(1, 10)
print(number)
```

This says: *"Bring in the `random` library, then use its `randint` function to pick a number between 1 and 10."*

---

## Problem 1: Emojize
📁 `emojize/emojize.py`
🔗 https://cs50.harvard.edu/python/psets/4/emojize/

> 📦 **Run this once in the terminal before you start:** `pip install emoji`

Use the `emoji` library to convert emoji **codes** (like `:thumbs_up:`) into actual emoji characters (👍).

**Write a program that:**
- Prompts the user with `Input: `
- Converts any emoji codes in the input
- Prints the result prefixed with `Output: `

**Examples:**

| Input | Output |
|-------|--------|
| `:thumbs_up:` | `👍` |
| `:money_bag:` | `💰` |
| `I love :pizza:!` | `I love 🍕!` |

**Hint:** The function you need is `emoji.emojize(text, language="alias")`.

---

## Problem 2: Frank, Ian and Glen's Letters
📁 `figlet/figlet.py`
🔗 https://cs50.harvard.edu/python/psets/4/figlet/

> 📦 **Run this once in the terminal before you start:** `pip install pyfiglet`

Implement a version of FIGlet — a program that turns text into big ASCII-art letters using the `pyfiglet` library.

**Your program must:**
- Accept either **zero** command-line arguments (pick a random font) **OR** **two** arguments: `-f` or `--font` followed by a font name
- Any other usage → print `Invalid usage` and call `sys.exit(1)`
- Prompt the user with `Input: `
- Print the text rendered in the chosen (or random) font

**Example usage:**
```bash
python figlet.py
python figlet.py -f slant
python figlet.py --font banner
```

**Hints:**
- `import sys` gives you `sys.argv` (the list of command-line arguments) and `sys.exit()`
- `sys.argv[0]` is always the script name; real arguments start at `sys.argv[1]`
- `from pyfiglet import Figlet` — then `figlet = Figlet()`, `figlet.getFonts()` returns a list of fonts, `figlet.setFont(font=...)` picks one, `figlet.renderText(text)` returns the big version
- `import random` — then `random.choice(list)` picks one at random

---

## Problem 3: Adieu, Adieu
📁 `adieu/adieu.py`
🔗 https://cs50.harvard.edu/python/psets/4/adieu/

> 📦 **Run this once in the terminal before you start:** `pip install inflect`

Implement a program that collects names one per line (until the user presses **Ctrl-D**), then prints `Adieu, adieu, to ...` with proper grammar using the `inflect` library.

**Rules:**
- 1 name → `Adieu, adieu, to Liesl`
- 2 names → `Adieu, adieu, to Liesl and Friedrich`
- 3 names → `Adieu, adieu, to Liesl, Friedrich, and Louisa`
- 4+ names → `Adieu, adieu, to Liesl, Friedrich, Louisa, and Kurt`

**The Oxford comma is non-negotiable.**

**Hints:**
- `import inflect`
- `p = inflect.engine()`
- `p.join(list_of_names)` does the hard work for you — commas, "and", Oxford comma included
- Use a `while True:` loop with `try: ... except EOFError:` to read names until Ctrl-D

---

## Problem 4: Guessing Game
📁 `game/game.py`
🔗 https://cs50.harvard.edu/python/psets/4/game/

Implement the classic guess-a-number game using `random`.

**Your program must:**
1. Prompt for `Level: ` — a **positive integer**. Re-prompt if invalid.
2. Pick a secret number between 1 and the level (inclusive) with `random.randint`
3. Prompt for `Guess: ` — also a positive integer. Re-prompt if invalid.
4. For each guess, print one of:
   - `Too small!`
   - `Too large!`
   - `Just right!` (then exit)

**Example:**
```
Level: 10
Guess: 5
Too small!
Guess: 8
Too large!
Guess: 7
Just right!
```

**Hints:**
- `import random`
- Wrap `int(input(...))` in `try/except ValueError` to validate
- Also reject zero and negatives (re-prompt)

---

## Problem 5: Little Professor
📁 `professor/professor.py`
🔗 https://cs50.harvard.edu/python/psets/4/professor/

Recreate the classic **Little Professor** toy — a calculator-shaped device that quizzes you on arithmetic.

**Your program must:**
1. Prompt for `Level: ` — must be `1`, `2`, or `3`. Re-prompt if invalid.
2. Generate **10 addition problems** where each operand has `level` digits:
   - Level 1 → single-digit operands (0–9)
   - Level 2 → two-digit operands (10–99)
   - Level 3 → three-digit operands (100–999)
3. For each problem, give the user **up to 3 tries**. Print `EEE` on each wrong answer.
4. After 3 wrong answers, print the correct answer and move on.
5. At the end, print the score as `Score: N` where N is the number they got right on their **first try**.

**Required functions:**
```python
def main():
    ...

def get_level():
    ...

def generate_integer(level):
    ...
```

`generate_integer(level)` must raise `ValueError` if level is not 1, 2, or 3.

**Hints:**
- `import random`
- `random.randint(0, 9)`, `random.randint(10, 99)`, `random.randint(100, 999)`
- Print the problem with an f-string: `f"{x} + {y} = "`

---

## Problem 6: Bitcoin Price Index
📁 `bitcoin/bitcoin.py`
🔗 https://cs50.harvard.edu/python/psets/4/bitcoin/

> 📦 **Run this once in the terminal before you start:** `pip install requests`

Implement a program that takes a number of Bitcoins as a command-line argument and prints the current total price in USD by querying a live API.

**Your program must:**
1. Expect exactly one command-line argument — the number of Bitcoins (int or float).
   - No argument → `sys.exit("Missing command-line argument")`
   - Non-numeric argument → `sys.exit("Command-line argument is not a number")`
2. Query the CoinDesk / CoinGecko API to get the current BTC price in USD
3. Multiply by the user's number and print it formatted as `$X,XXX.XXXX` (4 decimals, commas as thousands separators)

**Example:**
```bash
python bitcoin.py 1
$97,845.0244
```

**Hints:**
- `import requests, sys`
- Wrap the `requests.get(...)` call in `try: ... except requests.RequestException:` in case the network fails
- Use `response.json()` to parse the JSON reply into a Python dictionary
- Format with f-string: `f"${total:,.4f}"` — the `,` adds thousands commas, `.4f` gives 4 decimals
- CS50 originally used CoinDesk; if it's down, try CoinGecko: `https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd`

---

## Testing Your Code

Before submitting, test each problem with `check50`:
```bash
check50 --local cs50/problems/2024/python/emojize
check50 --local cs50/problems/2024/python/figlet
check50 --local cs50/problems/2024/python/adieu
check50 --local cs50/problems/2024/python/game
check50 --local cs50/problems/2024/python/professor
check50 --local cs50/problems/2024/python/bitcoin
```

---

## Saving Your Work

After completing each problem:

1. Click the **Source Control** icon (left sidebar)
2. Stage your changes (click the **+** button)
3. Type a commit message (e.g., "Complete emojize")
4. Click **Commit**
5. Click **Sync Changes**

**Do this after each problem so your work is saved!**

---

## Submission

When you've completed all six problems:
- Make sure all files are committed and synced
- Your work will be automatically recorded

---

## Getting Help

- Review the problem specifications at the CS50 links above
- Watch the lecture or shorts if you're stuck on concepts
- Test your code with different inputs
- Ask for help if needed!
