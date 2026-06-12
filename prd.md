# Product Requirements Document (PRD)
## MCQ Questions with Score Calculation System

**Version:** 1.0  
**Date:** June 12, 2026  
**Status:** Draft  

---

## 1. Overview

### 1.1 Purpose
This document outlines the product requirements for the **MCQ Questions with Score Calculation System** — a mini project designed to conduct multiple-choice quizzes and automatically calculate scores based on the user's correct answers.

### 1.2 Product Summary
The system displays a set of MCQ questions with multiple options, allows users to select answers, evaluates responses against a predefined answer key, and instantly displays the final result. It eliminates manual checking of answers and provides a fast, accurate way to evaluate quiz performance.

### 1.3 Target Users
- Students taking self-assessment quizzes
- Teachers and educators administering online tests
- Educational institutions conducting internal assessments
- Training organizations running knowledge checks

---

## 2. Goals and Objectives

### 2.1 Business Goals
- Reduce time spent on manual answer evaluation
- Provide instant and accurate score feedback
- Create a reusable, extendable quiz platform for educational use

### 2.2 Product Goals
- Display MCQ questions clearly with multiple selectable options
- Allow users to navigate and select one answer per question
- Calculate and display the final score instantly upon submission
- Ensure the system is intuitive and easy to use with minimal learning curve

### 2.3 Success Metrics
- Score calculation accuracy: 100%
- Quiz completion rate: ≥ 85%
- Average time-to-result after submission: < 1 second
- User satisfaction rating: ≥ 4/5

---

## 3. Scope

### 3.1 In Scope (v1.0)
- Display a fixed set of MCQ questions with 4 options each
- Single-answer selection per question
- Score calculation based on correct answers
- Instant result display showing score and correct/incorrect breakdown
- Basic responsive UI usable on desktop and mobile browsers

### 3.2 Out of Scope (v1.0 — Future Enhancements)
- User login and authentication system
- Timer / countdown per question or per quiz
- Database storage for questions and results
- Result history and analytics dashboard
- Question randomization and shuffling
- Multiple quiz categories or difficulty levels
- Admin panel for question management

---

## 4. Functional Requirements

### 4.1 Quiz Display
- **FR-01:** The system shall display one question at a time or all questions on a single scrollable page.
- **FR-02:** Each question shall display a question stem and exactly 4 answer options (A, B, C, D).
- **FR-03:** Answer options shall be presented as radio buttons to allow only one selection per question.
- **FR-04:** Questions shall be numbered sequentially (e.g., Q1, Q2, … Qn).

### 4.2 Answer Selection
- **FR-05:** The user shall be able to select one option per question.
- **FR-06:** The user shall be able to change their answer before submitting.
- **FR-07:** The system shall highlight the selected answer visually.

### 4.3 Submission
- **FR-08:** The system shall provide a "Submit" button to finalize and evaluate all answers.
- **FR-09:** The system shall warn the user if any question is left unanswered before submission.

### 4.4 Score Calculation
- **FR-10:** Upon submission, the system shall compare each user answer against the predefined answer key.
- **FR-11:** The system shall calculate the total score as: `Score = (Number of Correct Answers / Total Questions) × 100`.
- **FR-12:** The result page shall display the total score, number of correct answers, and number of incorrect answers.

### 4.5 Result Display
- **FR-13:** The result page shall show the final score prominently (e.g., "You scored 7 out of 10").
- **FR-14:** The result page shall show a per-question breakdown indicating correct or incorrect.
- **FR-15:** The system shall provide a "Retake Quiz" or "Try Again" option on the result page.

---

## 5. Non-Functional Requirements

| ID | Requirement | Target |
|----|------------|--------|
| NFR-01 | Performance — Score must be calculated and displayed within 1 second of submission | < 1 second |
| NFR-02 | Usability — UI must be self-explanatory without any tutorial | Usability score ≥ 4/5 |
| NFR-03 | Compatibility — Must work on modern browsers (Chrome, Firefox, Safari, Edge) | 100% compatibility |
| NFR-04 | Responsiveness — UI must be usable on screens ≥ 320px wide | All screen sizes ≥ 320px |
| NFR-05 | Accuracy — Score calculation must be 100% accurate | Zero calculation errors |
| NFR-06 | Maintainability — Questions and answers must be easy to update without UI changes | Config/data separation |

---

## 6. User Stories

| ID | As a… | I want to… | So that… |
|----|-------|-----------|---------|
| US-01 | Student | See all quiz questions with clear options | I can read and answer each one |
| US-02 | Student | Select one answer per question | My response is captured correctly |
| US-03 | Student | Change my answer before submitting | I can correct mistakes |
| US-04 | Student | Submit my quiz and see my score instantly | I know how well I performed |
| US-05 | Student | See which answers were correct or wrong | I can learn from my mistakes |
| US-06 | Teacher | Easily update questions and answers | I can customize the quiz content |
| US-07 | Student | Retake the quiz | I can practice and improve my score |

---

## 7. System Architecture (High Level)

```
┌──────────────────────────────────────────────┐
│                  User Interface               │
│  ┌────────────┐  ┌──────────┐  ┌──────────┐  │
│  │ Quiz Page  │  │ Submit   │  │ Result   │  │
│  │ (Questions)│→ │ Button   │→ │ Page     │  │
│  └────────────┘  └──────────┘  └──────────┘  │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│               Quiz Logic Layer                │
│   Answer Key Matching + Score Calculation     │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│               Data Layer                      │
│   Questions Array / JSON Config File          │
└──────────────────────────────────────────────┘
```

---

## 8. UI/UX Requirements

- **Layout:** Clean, distraction-free interface with clear question numbering
- **Typography:** Readable font size (minimum 16px for body text)
- **Color Feedback:** Green highlight for correct answers, red for incorrect on result page
- **Accessibility:** Keyboard-navigable; ARIA labels on radio buttons
- **Progress Indicator:** Optional progress bar showing quiz completion (e.g., "Question 3 of 10")

---

## 9. Data Requirements

### 9.1 Question Data Structure
Each question shall be stored in a structured format (e.g., JSON array):

```json
{
  "id": 1,
  "question": "What is the capital of France?",
  "options": {
    "A": "Berlin",
    "B": "Madrid",
    "C": "Paris",
    "D": "Rome"
  },
  "correct_answer": "C"
}
```

### 9.2 Data Storage (v1.0)
- Questions and answer keys are stored as a static JSON file or hardcoded array
- No server-side database required for v1.0
- User responses are stored in-memory (session only; not persisted)

---

## 10. Assumptions and Constraints

**Assumptions:**
- Questions are predefined and do not change dynamically in v1.0
- Each question has exactly one correct answer
- The system is used for informational/educational purposes only

**Constraints:**
- v1.0 is a frontend-only implementation (HTML/CSS/JS or equivalent)
- No backend or database in v1.0
- Internet connection not required for v1.0 (fully client-side)

---

## 11. Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| Incorrect score due to logic bug | Low | High | Unit test the score calculation function |
| User submits without answering all questions | Medium | Medium | Show warning prompt before submission |
| UI breaks on small screens | Medium | Medium | Test responsiveness across screen sizes |
| Questions become outdated | Low | Low | Separate question data from UI code for easy updates |

---

## 12. Future Enhancements (Roadmap)

| Phase | Feature |
|-------|---------|
| v2.0 | Countdown timer per quiz or per question |
| v2.0 | User login and profile system |
| v2.0 | Database-backed question bank |
| v3.0 | Admin panel to add/edit/delete questions |
| v3.0 | Result history and performance analytics |
| v3.0 | Multiple categories, difficulty levels, and tags |
| v4.0 | Randomized question order and option shuffling |
| v4.0 | Leaderboard and competitive scoring |

---

## 13. Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | | | |
| Developer | | | |
| QA Lead | | | |
| Stakeholder | | | |

---

*End of Document — PRD v1.0 — MCQ Questions with Score Calculation System*
