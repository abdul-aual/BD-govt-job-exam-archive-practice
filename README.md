# 🇧🇩 BD Exam Replica

### Experience Previous Exams. Practice Like the Real Exam.

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Web%20Based-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Language-JavaScript-yellow?style=for-the-badge&logo=javascript" />
  <img src="https://img.shields.io/badge/HTML5-HTML-orange?style=for-the-badge&logo=html5" />
  <img src="https://img.shields.io/badge/CSS3-CSS-blue?style=for-the-badge&logo=css3" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

<p align="center">
  <b>A web-based examination simulation platform that recreates previous government and non-government job examinations in Bangladesh.</b>
</p>

---

## 📌 About The Project

**BD Exam Replica** is a web-based MCQ examination practice platform designed for candidates preparing for competitive job examinations in Bangladesh.

The main goal of this project is to recreate previously held government and non-government job examinations in a realistic exam environment.

Instead of simply solving previous questions, candidates can experience an exam-like environment with a countdown timer, OMR-style answer selection, automatic submission, negative marking, and detailed result analysis.

Whether you are preparing for BCS, Bank Jobs, Primary Teacher Recruitment, NTRCA, or other competitive examinations, this platform helps you practice using questions from previous examinations.

> 🎯 **Practice Previous Exams. Experience Real Exam Conditions. Improve Your Performance.**

---

## ✨ Key Features

### 📝 Realistic Exam Simulation
- Recreates previously held government and non-government job examinations.
- Exam-wise question sets.
- Realistic examination interface.
- Timed MCQ examination environment.

### ⏱️ Countdown Timer
- Each examination has its own duration.
- Live countdown during the examination.
- Automatic submission when the timer reaches zero.

### 🔒 OMR-Style Answer Locking
- Once an option is selected, the answer becomes locked.
- Users cannot change or deselect their selected answers.
- Selected options are visually highlighted.
- No unnecessary confirmation messages.

### 📊 Automatic Result Calculation
After submitting an examination, the system automatically calculates:

- Total MCQs
- Correct answers
- Incorrect answers
- Skipped questions
- Total marks obtained

**Mark Calculation Formula:**

`Total Marks = (Correct Answers × Positive Mark) − (Incorrect Answers × Negative Mark)`

### 🔍 Detailed Answer Review

After submission, candidates can review their answers using two independent filters:

- **Incorrect Questions:** Displays incorrectly answered questions.
- **Skipped Questions:** Displays unanswered questions.

Visual answer indicators:

| Indicator | Meaning |
|---|---|
| 🟢 Green | Correct answer |
| 🔴 Red | Incorrectly selected answer |
| ⚪ Neutral | Other options |

Users can select both review filters simultaneously.

### ⚠️ Temporary Result Protection
- Results remain available only in the current page session.
- Results are not stored in a database or browser storage.
- A warning is displayed after final submission.
- Browser reload or page exit triggers a