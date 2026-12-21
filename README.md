# 📊 Student Performance Management System

A lightweight Python script designed to store, evaluate, and generate formatted academic performance reports for students across multiple technical subjects (**Python, SQL, Excel, and PowerBI**).

---

## 🚀 Features

- **Structured Data Storage:** Stores student profiles (Roll No, Name, Branch) and subject-wise marks using a list of dictionaries.
- **Automated Calculations:** Computes total marks (out of 400), subject average, and overall percentage.
- **Pass/Fail Evaluation:** Checks individual subject thresholds (minimum 40 marks required per subject to pass).
- **Dynamic Grading System:** Assigns grades (`A+` down to `D` or `Fail`) based on overall average and pass status.
- **Formatted Report Output:** Displays clean, structured performance records in the console for every student.

---

## 🛠️ Tech Stack

- **Language:** Python 3.x
- **Core Concepts Used:** Lists, Dictionaries, Functions, Conditional Statements (`if-elif-else`), and Loops (`for`).

---

## 📋 Grading Criteria

| Average Score | Grade | Status |
| :--- | :---: | :---: |
| **90 – 100** | `A+` | Pass |
| **80 – 89** | `A` | Pass |
| **70 – 79** | `B+` | Pass |
| **60 – 69** | `B` | Pass |
| **50 – 59** | `C` | Pass |
| **40 – 49** | `D` | Pass |
| **Below 40** *(in any subject)* | `Fail` | Fail |

---

## 💻 How to Run

1. **Clone the repository** (or download the `.py` file):
   ```bash
   git clone https://github.com
