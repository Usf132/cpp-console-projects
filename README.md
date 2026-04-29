# C++ Console Projects

A collection of C++ console-based applications built to practice:

- Object-Oriented Programming (OOP)
- Data Structures & Algorithms
- File Handling (I/O)
- Problem Solving
- System Design Basics

---

cpp-console-projects/
│
├── common/
│   ├── utils.h          # Shared utilities
│   ├── encryption.h     # For WhatsApp
│   └── validation.h     # Input validation
│
├── WhatsApp_Messaging_System/
│   ├── source.cpp
│   ├── data/
│   │   ├── users.dat
│   │   └── messages/
│   └── README.md
│
├── Hospital_Management_System/
│   ├── source.cpp
│   ├── data/
│   │   ├── patients.dat
│   │   ├── doctors.dat
│   │   └── bills.dat
│   └── README.md
│
├── Trie/
│   ├── source.cpp
│   ├── dictionary.txt   # Sample word list
│   └── README.md
│
├── Image_Processing/
│   ├── source.cpp
│   ├── input/
│   │   ├── sample.ppm
│   │   └── sample.pgm
│   └── output/
│
├── TicTacToe/
│   ├── source.cpp
│   ├── scores.txt       # High scores
│   └── README.md
│
├── CMakeLists.txt       # Build system
└── README.md

---

## 📁 Projects Overview

### 1. WhatsApp Messaging System
**Concepts:** OOP, File Handling, User Management  
**Features:**  
- User registration and login  
- Send/receive messages  
- Chat history persistence  
- Real-time-like chat simulation

### 2. Hospital Management System
**Concepts:** OOP, File Handling, Data Structures (Linked Lists/Arrays)  
**Features:**  
- Patient registration and record management  
- Doctor appointment scheduling  
- Billing system  
- Search patient by ID/name

### 3. Trie Implementation
**Concepts:** Advanced Data Structures, Recursion, String Processing  
**Features:**  
- Insert words  
- Search words/prefixes  
- Auto-complete suggestions  
- Delete words from trie

### 4. Image Processing
**Concepts:** File I/O (binary), 2D Arrays, Algorithms  
**Features:**  
- Read/write PGM/PPM images  
- Grayscale conversion  
- Brightness/contrast adjustment  
- Basic filters (blur, edge detection)

### 5. Tic Tac Toe Game
**Concepts:** 2D Arrays, Game Logic, AI basics  
**Features:**  
- Two-player mode  
- Player vs Computer mode  
- Win/draw detection  
- Score tracking

---

## 🛠️ How to Compile & Run

### Prerequisites
- C++ compiler (g++, clang++, or MSVC)
- Make (optional)

### Compile Individual Project
```bash
# Navigate to project directory
cd WhatsApp_Messaging_System

# Compile
g++ source.cpp -o whatsapp.exe

# Run
./whatsapp.exe   # Linux/Mac
whatsapp.exe     # Windows
