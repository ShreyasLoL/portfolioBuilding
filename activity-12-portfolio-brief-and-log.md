# Activity 12: Building Your Portfolio Blog by Prompting an AI Assistant

**Student:** Shreyas (`R25EI041`) | **Semester / Branch:** 3rd Semester, B.Tech CSE (REVA University)

---

## 1. Portfolio Brief (1–2 Pages)

### Who I Am
- **Name:** Shreyas
- **SRN:** `R25EI041`
- **Semester & Branch:** 3rd Semester, B.Tech Computer Science & Engineering, REVA University
- **Email:** `shreyasisutrave.06@gmail.com`
- **GitHub:** `https://github.com/ShreyasLoL`
- **HackerRank:** `https://www.hackerrank.com/profile/shreyasisutrave1`

### Short Bio
I am a 2nd-year (3rd-semester) Computer Science & Engineering student at REVA University building a strong foundation in C/C++ systems programming, data structures and algorithms, and frontend web development. Through my studio coursework and independent practice, I focus on writing tested, well-documented code and maintaining clean version-controlled repositories on GitHub.

### What I Built (Activities 1–4 & Portfolio Coursework)
1. **Hello World & Multi-Language Dev Environment (`portfolioBuilding`):**
   Configured VS Code and Git/GitHub workflows, writing and running starter programs across C, C++, Java, and Python (`https://github.com/ShreyasLoL/portfolioBuilding`).
2. **Collaborative Web Concept (`FORME`):**
   Built a responsive, dependency-free frontend web application using semantic HTML, custom CSS, and vanilla JavaScript.
3. **Simple Line Editor in C (`portfolioBuilding/5/5_Nov`):**
   Implemented a terminal-based line editor in C using dynamically resizing `char*` arrays (`malloc`/`realloc`), supporting `insert`, `delete`, `display`, file `save`/`load`, `search`, and `count`.
4. **LeetCode Solutions Log (`leetcode-solutions`):**
   Solved 9 LeetCode problems in C++ (including *Two Sum*, *Add Two Numbers*, *Longest Substring Without Repeating Characters*, *Median of Two Sorted Arrays*, *Longest Palindromic Substring*, *Zigzag Conversion*, *Reverse Integer*, *String to Integer (atoi)*, and *Palindrome Number*), organized into topic folders with local test cases, complexity notes, Accepted screenshots, and a progress tracker (`https://github.com/ShreyasLoL/leetcode-solutions`).
5. **HackerRank 3rd-Semester Portfolio (`HackerRank-3rdSem-Portfolio`):**
   Earned a 3-Star Problem Solving badge and documented 6 C++ solutions (*2D Array - DS*, *Dynamic Array*, *Left Rotation*, *Sparse Arrays*, *Array Manipulation*, and *Jenny's Subtrees*) with Big-O complexity analysis (`https://github.com/ShreyasLoL/HackerRank-3rdSem-Portfolio`).

### Technical Skills
- **Languages:** C, C++, Python, Java, HTML, CSS, JavaScript
- **Core CS:** Data Structures & Algorithms, Time & Space Complexity Analysis, Dynamic Memory Management
- **Tools:** Git, GitHub, VS Code, Clang/GCC

### Career & Learning Goal
I am aiming for a summer software engineering internship where I can contribute to backend or systems codebases, learn from experienced engineers through code reviews, and continue growing my open-source presence.

---

## 2. Prompt Log

### Initial Generation Prompt
> Create a single-file, responsive personal portfolio webpage (`index.html` with embedded CSS) for **Shreyas** (`R25EI041`), a 3rd-semester B.Tech CSE student at REVA University. Include:
> 1. **Hero:** Name, tagline ("3rd-Semester CSE Student | C++, Systems & Web Learner"), and quick navigation links (About, Projects, Skills, Contact).
> 2. **About:** A concise 3–4 sentence first-person bio covering C/C++ programming, DSA practice, and web development.
> 3. **Projects:** Cards with 1–2 line descriptions and working links to `https://github.com/ShreyasLoL/portfolioBuilding` (Hello World & C Line Editor), `https://github.com/ShreyasLoL/leetcode-solutions` (9 C++ LeetCode solutions), and `https://github.com/ShreyasLoL/HackerRank-3rdSem-Portfolio` (6 C++ HackerRank solutions + 3-Star badge).
> 4. **Skills:** Clean badges for C, C++, Python, Java, HTML/CSS, JavaScript, Git/GitHub, and Data Structures & Algorithms.
> 5. **Contact:** Email (`shreyasisutrave.06@gmail.com`), GitHub (`https://github.com/ShreyasLoL`), and HackerRank (`https://www.hackerrank.com/profile/shreyasisutrave1`).
>
> Use a clean dark slate/indigo theme with crisp typography, high contrast, and mobile responsiveness.

- **Note on Initial Output:** Generated the full single-page layout with all sections and repo links, but the About section was slightly wordy and the hero lacked direct CTA buttons to GitHub and Projects.

### Follow-Up Refinement Prompt 1
> Shorten the About section to 3 crisp sentences, and add two clear action buttons in the Hero ("View Projects" and "GitHub Profile") so visitors can jump straight to my work.

- **What Changed (Before → After):** Replaced the 5-sentence About paragraph with a tighter 3-sentence bio and added primary/secondary CTA buttons in the hero header.

### Follow-Up Refinement Prompt 2
> Make sure the Projects section explicitly highlights the Hello World / Multi-Language setup (`portfolioBuilding`) and the `leetcode-solutions` repo with clickable links, and improve the mobile card spacing so it stacks cleanly on narrow screens.

- **What Changed (Before → After):** Split `portfolioBuilding` into clear project cards linking to the repo, ensured `leetcode-solutions` mentions C++ local tests and complexity docs, and tightened CSS grid breakpoints for mobile viewports.

---

## 3. Reflection

The follow-up prompt asking to tighten the About section and add direct hero CTA buttons produced the biggest improvement, turning a generic page into a focused developer portfolio. In the initial output, the AI wrote an overly long bio and grouped my coursework vaguely; specifying the exact repository URLs and 3-sentence limit in follow-up prompts fixed both without touching any code manually.
