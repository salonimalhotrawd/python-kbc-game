# 🎮 Python KBC Game

A command-line implementation of the **Kaun Banega Crorepati (KBC)** quiz game built using Python. The game presents multiple-choice questions, tracks prize money, and allows players to quit at any point or continue until they answer incorrectly.

## 📌 Features

- 🎯 15 Multiple Choice Questions
- 💰 Prize money for each level
- 🏆 Safe milestone levels
- 🚪 Quit the game anytime
- ✅ Answer validation
- 📚 Questions stored using both **Lists** and **Dictionaries**
- 💵 Currency formatting for prize money
- 🖥️ Interactive command-line interface

---

## 📂 Project Structure

```
python-kbc-game/
│
├── gameData.py          # Questions and prize levels
├── kbc-python.py        # List-based implementation
├── quiz-python.py       # Dictionary-based implementation
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/python-kbc-game.git
```

### 2. Navigate to the project folder

```bash
cd python-kbc-game
```

### 3. Run the project

#### List-based version

```bash
python kbc-python.py
```

#### Dictionary-based version

```bash
python quiz-python.py
```

---

## 🎮 How to Play

1. The game displays one question at a time.
2. Each question has four options.
3. Enter the option number:

```
1
2
3
4
```

or type

```
yes
```

to quit the game.

4. Correct answers move you to the next level.
5. A wrong answer ends the game.
6. The game displays the final amount you take home.

---

## 💰 Prize Levels

| Question | Prize Money |
|----------|------------:|
| 1 | ₹1,000 |
| 2 | ₹2,000 |
| 3 | ₹3,000 |
| 4 | ₹5,000 |
| 5 | ₹10,000 |
| 6 | ₹20,000 |
| 7 | ₹40,000 |
| 8 | ₹80,000 |
| 9 | ₹1,60,000 |
| 10 | ₹3,20,000 |
| 11 | ₹6,40,000 |
| 12 | ₹12,50,000 |
| 13 | ₹25,00,000 |
| 14 | ₹50,00,000 |
| 15 | ₹1,00,00,000 |

---

## 🛠️ Python Concepts Used

- Variables
- Lists
- Dictionaries
- Loops
- Conditional Statements
- User Input
- Functions
- String Formatting
- Enumerate
- Module Import

---

## 📸 Sample Output

```
Question for Rs. ₹1,000

What is the capital of India?

a. Mumbai
b. New Delhi
c. Chennai
d. Kolkata

Enter your answer (1-4): 2

✅ Correct Answer!
You have won ₹1,000
```

---

## 📚 Learning Objectives

This project was built to practice:

- Python Fundamentals
- Data Structures
- Command Line Applications
- Modular Programming
- Writing Clean and Readable Code

---

## 🔮 Future Improvements

- ⏳ Timer for each question
- ❤️ Lifelines (50-50, Audience Poll, Phone a Friend)
- 🎲 Randomized questions
- 💾 High score using file handling
- 📄 Questions loaded from JSON
- 🎨 Better terminal UI with colors
- 🧩 Object-Oriented Programming (OOP) version

---

## 👩‍💻 Author

**Saloni Malhotra**

GitHub: https://github.com/salonimalhotrawd

---

⭐ If you found this project helpful, consider giving it a star!
