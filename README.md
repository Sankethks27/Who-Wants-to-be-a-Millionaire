# 🏆 Who Wants to Be a Millionaire?

A simple, interactive **command-line quiz game built with Python**, inspired by the popular television game show *Who Wants to Be a Millionaire?*. Test your general knowledge by answering multiple-choice questions correctly and progressing through increasingly valuable prize levels.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-Command%20Line-informational)
![Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen)

## 📖 About the Project

This beginner-friendly Python project demonstrates fundamental programming concepts through a terminal-based quiz. The player answers a series of general-knowledge questions, each with four possible answers. A correct answer advances the game and displays the prize for that round. An incorrect answer reveals the correct option and ends the game.

## ✨ Features

- **11 general-knowledge questions** covering subjects such as geography, science, literature, and mathematics.
- **Four answer options** (a, b, c, d) for each question.
- **Immediate answer checking** with feedback on whether the selected option is correct.
- **Prize progression** displayed after each correct answer.
- **Game-over behavior** after the first incorrect answer.
- **No external dependencies** — uses Python's built-in features only.

## 🛠️ Tech Stack

- **Language:** Python 3
- **Interface:** Terminal / Command Line
- **Libraries:** None required

## 📂 Project Structure

```text
Who-Wants-to-be-a-Millionaire/
├── main.py       # Questions, answers, prize amounts, and quiz logic
└── README.md     # Project documentation
```

## 🚀 Getting Started

### Prerequisites

Install **Python 3** and make sure it is available from your terminal.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Sankethks27/Who-Wants-to-be-a-Millionaire.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Who-Wants-to-be-a-Millionaire
   ```

3. Run the game:

   ```bash
   python main.py
   ```

   If your system uses `python3` for Python 3, run `python3 main.py` instead.

## 🎮 How to Play

1. Read the question displayed in the terminal.
2. Review its four answer options, labeled **a**, **b**, **c**, and **d**.
3. Enter the **number** corresponding to your answer:

   | Option | Enter |
   |:------:|:-----:|
   | a | `1` |
   | b | `2` |
   | c | `3` |
   | d | `4` |

4. If your answer is correct, the game displays your prize amount and moves to the next question.
5. If your answer is incorrect, the game reveals the correct option and ends.
6. Answer all 11 questions correctly to reach the final prize level.

> **Note:** Enter a number from 1 to 4. The current code does not handle non-numeric input, so entering text will produce a Python error.

## 💻 Sample Gameplay

```text
Which animal is known as the King of the Jungle?
a. Lion
b. Elephant
c. Tiger
d. Gorilla
Enter your answer. 1 for a, 2 for b, 3 for c, 4 for d
1
Correct Answer
You won 100000

What is the capital of France?
a. Berlin
b. Paris
c. Rome
d. London
Enter your answer. 1 for a, 2 for b, 3 for c, 4 for d
2
Correct Answer
You won 320000
```

## 💰 Prize Levels

The current implementation awards the following displayed prize amounts for consecutive correct answers:

| Question | Prize amount |
|:--------:|-------------:|
| 1 | 100,000 |
| 2 | 320,000 |
| 3 | 400,000 |
| 4 | 450,000 |
| 5 | 500,000 |
| 6 | 1,000,000 |
| 7 | 2,000,000 |
| 8 | 3,000,000 |
| 9 | 4,000,000 |
| 10 | 5,000,000 |
| 11 | 6,000,000 |

> The values are shown as defined in `main.py`; the game does not specify a currency or maintain a separate cumulative balance.

## 🧠 How It Works

The game stores each question as a list containing the question text, four options, and the index (1–4) of the correct answer. A `for` loop displays each question and its options. The player's input is converted to an integer and compared with the stored correct-answer index. Correct answers trigger a prize message; the first incorrect answer triggers a message and `break`, ending the loop.

## 🔮 Possible Future Improvements

These features are **ideas for future development** and are not part of the current code:

- Validate user input and allow retries for invalid entries.
- Add lifelines such as **50:50**, **Ask the Audience**, and **Phone a Friend**.
- Randomize question order and expand the question bank.
- Introduce difficulty levels or a countdown timer.
- Track scores and save high scores.
- Build a graphical or web-based interface.

## 👨‍💻 Author

Created by **[Sankethks27](https://github.com/Sankethks27)**.

## ⭐ Support

If you enjoy this project, consider giving the [repository](https://github.com/Sankethks27/Who-Wants-to-be-a-Millionaire) a star!

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
