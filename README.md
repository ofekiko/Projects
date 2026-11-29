# Projects

A collection of course and personal projects from my Computer Science degree at Bar-Ilan University.

| Project | Type | Stack |
|---|---|---|
| [PigeonUI – Email Platform](#pigeonui--email-platform-team-project) ⭐ | Team project | C++, Node.js, MongoDB, React, Java (Android), Docker |
| [Minesweeper](#minesweeper) | Personal | Python, Tkinter |
| [BrickOut](#brickout) | Course | Java |
| [Assembly Projects](#assembly-projects) | Course | x86-64 Assembly |

---

## PigeonUI – Email Platform (team project)

📁 [`Gmail-Project/`](./Gmail-Project)

A Gmail-inspired email platform built over five stages of the **Advanced Systems Programming** course by a team of three.
It started as a C++ console app ([first stage repo](https://github.com/ofekiko/Gmail-Project)) and grew into a full system of four services:

- **C++ blacklist server:** a multi-threaded TCP server (POSIX sockets, a thread per client, a mutex-protected shared Bloom filter) that checks URLs in emails against a blacklist and confirms Bloom-filter positives against the stored list.
- **Node.js / Express REST API** with MongoDB and JWT authentication, which queries the C++ server to filter spam.
- **React web client.**
- **Android app** in Java (MVVM, Room caching).

Everything runs together with **Docker Compose**. Full usage instructions are in the project's [wiki](./Gmail-Project/wiki/Home.md).

**My part:** I implemented the Bloom filter and the URL check / delete logic, wrote the file I/O for the blacklist and unit tests for the core classes, and managed the team's Jira board.

---

## Minesweeper

📁 [`Minesweeper/`](./Minesweeper) · Python, Tkinter

The classic game with a Tkinter GUI: board generation, recursive reveal of empty cells, flagging, and win/loss detection, organized with object-oriented design.

```bash
cd Minesweeper
python Minesweeper.py
```

---

## BrickOut

📁 [`BrickOut/`](./BrickOut) · Java

A Breakout-style arcade game built in an object-oriented programming course: a game loop with animation, collision detection, and basic game physics.

---

## Assembly Projects

📁 [`Assembly Projects/`](./Assembly%20Projects) · x86-64 Assembly

Course assignments in low-level programming: function calls and the stack, and a small guessing game. The source files are commented to explain the logic.
