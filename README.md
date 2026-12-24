Mini Shell

A simple Unix-like command-line interpreter (shell) written in C for our Operating Systems course.
We used Flex and Bison to handle tokenizing and parsing the commands, and standard POSIX system calls (fork, execvp, waitpid, pipe, dup2, open, close) to run them and manage processes.
How to Build and Run
Make sure you have gcc, flex, bison, and make installed on your machine.

To compile the project:
make

To run the shell:
./minishell
To clean up the build files:
make clean

Features

Running basic system commands (e.g., ls, cat, echo)
Built-in commands (cd, pwd, exit)
Input and output redirection (<, >, >>)
Piping between commands (|)
Running processes in the background (&)
Basic environment variable expansion ($VAR)
Simple syntax error handling
