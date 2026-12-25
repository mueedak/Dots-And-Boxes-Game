<div align="center">

# 🔴 Dots & Boxes 🔵

**The notebook classic, rebuilt with a C++ backend and a web frontend**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

*Data Structures & Algorithms semester project, Air University*

</div>

---

## 🎬 Video Demo



https://github.com/user-attachments/assets/9cb607a6-f7ad-40d7-a7d5-51cbcdc177e7



## ✨ Features

- 👥 **Multiplayer** on the same Wi-Fi with a 4-digit room code
- 🤖 **Single player** against the computer (Easy / Hard)
- 🔤 Player name autocomplete
- 🏆 Leaderboard

## 🧠 DSA Behind the Board

| Concept | Where it is used |
|---|---|
| Minimax + alpha-beta pruning | Hard bot |
| Max-heap | Checking the best moves first |
| Queue | Counting chain captures (Easy bot) |
| Linked stack | Tracking every move |
| Trie | Name autocomplete |
| Merge sort on linked list | Leaderboard |
| Raw TCP sockets | C++ web server, no frameworks |

## 🚀 Getting Started

**Requirements:** g++ (MSYS2 UCRT64 on Windows) and a modern browser.

```bash
git clone https://github.com/mueedak/REPO_NAME.git
cd REPO_NAME
g++ -std=c++17 *.cpp -o server -lws2_32
./server
```

Then open `http://localhost:PORT` in your browser.

## 🎮 How to Play

1. Players take turns drawing a line between two adjacent dots.
2. Complete the fourth side of a box to claim it and play again.
3. When all boxes are filled, the player with the most boxes wins.

**Same Wi-Fi match:** one player creates a room, the other opens `http://HOST_IP:PORT` and enters the 4-digit code.

## 👨‍💻 Team

- [Mueed Ahmed Khan](https://github.com/mueedak)
- [Nauman Saleem Mirza](https://github.com/naumansaleemirza)
- Muhammad Haseeb Tariq

## 🙏 Acknowledgements

Thanks to **Dr. Ashfaq Hussain Farooqi** (DSA theory) and **Sir Sagheer Ahmed** (DSA lab) for their guidance.
