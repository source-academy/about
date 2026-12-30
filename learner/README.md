---
permalink: /learner/
redirect_from: /learner/README.html
label: Learners
---

# Resources for learners

This page is for people who learn to program with Source Academy, whether or not they take a course. Source Academy was originally developed for courses that use SICP JS. Today its textbooks are editions of *Structure and Interpretation of Computer Programs* (SICP), and you can work in JavaScript, Python or Scheme, or you can add your own programming language and pedagogical material:

| | [JavaScript](#javascript) | [Python](#python) | [Scheme](#scheme) |
|---|---|---|---|
| Textbook | SICP JS | SICP, Python edition | SICP, the original |
| Read the book in Source Academy | yes | yes, chapters 1 to 4 | yes |
| Run programs in the [playground](https://sourceacademy.org/playground) | yes | yes | yes |
| A language for each chapter, 1 to 4 | yes | yes | yes |

To start, open the [playground](https://sourceacademy.org/playground) and choose your language in the menu at the top right. If you take a course, check with your instructor which language to choose, and which of these options applies to you:

- [Learn with Source Academy](../vanilla/README.md) (public site)
- [Learn with Source Academy @ X](x/README.md)

## JavaScript

The languages JavaScript §1 to §4 (also called Source §1 to §4) are sublanguages of JavaScript, one for each of the chapters 1 to 4 of SICP JS.

- [Interactive SICP JS](https://sourceacademy.org/sicpjs): online version of the textbook *Structure and Interpretation of Computer Programs, JavaScript Edition*
- [SICP JS in print](https://mitpress.mit.edu/books/structure-and-interpretation-computer-programs-1): print version of the textbook, published by MIT Press
- [SICP JS in PDF](https://sicp.sourceacademy.org/sicpjs.pdf): latest PDF, subject to a [CC BY-NC-SA license](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- [Programs of SICP JS](https://sicp.sourceacademy.org/sicpjs.zip): all programs of the book, in a zip file
- [The JavaScript languages](https://docs.sourceacademy.org/javascript/): what each of them supports
- [Learn with SICP JS without Source Academy](../package/README.md)

## Python

The playground offers Python §1 to §4, sublanguages of Python for the chapters 1 to 4 of the textbook, and §4 Typed, an extension of §4. It also offers full Python, run by CPython in your browser. Some of the choices of engine for the sublanguages are marked experimental.

- [Interactive SICPy](https://sourceacademy.org/sicpy): online version of the Python edition of SICP, chapters 1 to 4
- [SICPy in PDF](https://sicp.sourceacademy.org/sicpy.pdf): latest PDF
- [Programs of SICPy](https://sicp.sourceacademy.org/sicpy.zip): all programs of the book, in a zip file
- [The Python languages](https://docs.sourceacademy.org/python/): what each of them supports
- Without Source Academy: the package [`sourceacademy-sicp`](https://pypi.org/project/sourceacademy-sicp/) (`pip install sourceacademy-sicp`) provides the functions that the book assumes. Put `from sicp import *` at the top of your program. Unlike the sublanguages in Source Academy, CPython limits the depth of recursion, so some programs of the book do not scale.

## Scheme

The playground offers Scheme §1 to §4, sublanguages of Scheme for the chapters of SICP, with §4 also serving chapter 5. It also offers full Scheme, without the restrictions of the chapters. All of them are run by [`scm-slang`](https://github.com/source-academy/scm-slang), which is experimental and covers a part of Scheme: for example, there are no macros, characters or named `let`. See [how it differs from standard Scheme](https://github.com/source-academy/scm-slang#readme).

- [Interactive SICP](https://sourceacademy.org/sicp): online version of the original Scheme edition of SICP
- [SICP in PDF](https://sicp.sourceacademy.org/sicp.pdf): the original Scheme edition
- [Programs of SICP](https://sicp.sourceacademy.org/sicp.zip): all programs of the book, in a zip file
- [Specification of the Scheme language for chapter 3](https://source-academy.github.io/scm-slang/scheme_3.pdf)
- [Comparison edition of SICP and SICP JS](https://sicp.sourceacademy.org): Scheme and JavaScript side by side
- [Comparison edition of SICP and SICPy](https://sicp.sourceacademy.org/split_py/): Scheme and Python side by side

## For all languages

- [SICP on GitHub](https://github.com/source-academy/sicp): the three editions of the book; contributions are welcome
- [Documentation for learners](https://docs.sourceacademy.org/learner/): the REPL, keyboard shortcuts, versions and names
- [Modules](https://source-academy.github.io/modules/documentation/): the libraries that programs can import, such as runes, curves and sounds
- [Videos](https://www.youtube.com/@sourceacademy1027): YouTube channel on Source Academy and its tools

# Resources for educators who use SICP JS

The educators in the Source Academy community might find the following resources useful. In addition, the NUS instructor team provides educator material including homework assignments, exams of previous years with solutions, and weekly classroom exercises. Email [sourceacademy@nus.edu.sg](mailto:sourceacademy@comp.nus.edu.sg) to get access to these resources. 

Educators have the following options to work with [SICP JS](https://sourceacademy.org/sicpjs/):
- Not use Source Academy: You can use SICP JS with the IDE of your choice; [see here](../package/README.md) for more information
- Use the public version of the Source Academy; [see here](../vanilla/README.md) how [Source Academy](https://sourceacademy.org/) supports your course
- Source Academy @ NUS: An extension of Source Academy; [go here](https://sourceacademy.nus.edu.sg) to create your account and start your course
- Deploy your own Source Academy @ X; [see here](../deployment/README.md) how to do that

Educators who have used the original Scheme-based SICP book may appreciate our [Scheme-JavaScript Comparison Edition](https://sicp.sourceacademy.org), where SICP and SICP JS can be viewed side-by-side.

## Resources for educators who use [Source Academy @ NUS](https://sourceacademy.nus.edu.sg/)

- Register as instructor: send an email to [source.academy.nus@gmail.com](mailto:source.academy.nus@gmail.com)
- [Guide for authoring and uploading assessments](../educator/assessment/README.md): homework submissions stored on the **Source Academy @ NUS** or any other Source Academy server, graded by you and your assistants or auto-graded
- [Guide for managing contest voting](../educator/voting/README.md): setup for students to vote for the most popular submissions in a contest 
- [Guide for setting up a Source Academy game](../educator/game/README.md): game provides context for homework assignments

## Courses using SICP JS and Source Academy

- [CS1101S at NUS](https://www.comp.nus.edu.sg/~cs1101s): CS1 course for Computer Science majors at National University of Singapore, using SICP JS since 2012
- [A Taste of Programming with SICP JS](https://about.sourceacademy.org/IAP/): MIT course during Independent Activity Period, January 18-28, 2022
- [Program construction and data structures](https://www.uu.se/utbildning/kursplan?query=47706): CS1 course for Computer Science majors at Uppsala University in Sweden, using SICP JS since 2022

