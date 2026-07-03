# File Access and I/O Investigation -- Technical Observations

## 1. Open Files Identified

**Observation:**\
I used the `lsof` command to identify files that were currently open by
running processes. It displayed the process ID, user, file descriptor,
and the file being accessed. This helped me understand which process was
using the file.

------------------------------------------------------------------------

## 2. File Descriptor Observations

**Observation:**\
Linux assigns a file descriptor to every open file or input/output
stream. I observed that descriptor **0** represents standard input
(stdin), **1** represents standard output (stdout), and **2** represents
standard error (stderr). These descriptors allow the operating system to
manage file access efficiently.

------------------------------------------------------------------------

## 3. Output Redirection

**Observation:**\
Using the `>` operator, I redirected the output of a command to a file
instead of displaying it on the terminal. If the file did not exist,
Linux created it automatically. This feature is useful for storing logs
or command results.

------------------------------------------------------------------------

## 4. Error Redirection

**Observation:**\
I used the `2>` operator to redirect error messages to a separate file.
This allowed normal output and error output to be handled independently,
making debugging and troubleshooting easier.

------------------------------------------------------------------------

## 5. Resource Limits Observed

**Observation:**\
The `ulimit -a` command displayed the resource limits configured for my
current shell, such as the maximum number of open files, stack size, and
process limits. These limits help prevent excessive resource usage by
applications.

------------------------------------------------------------------------

## 6. How Linux Manages File I/O

**Observation:**\
Linux manages file input and output using file descriptors maintained by
the kernel. Every open file is assigned a descriptor that applications
use to read from or write to files. Features like output redirection and
error redirection provide flexibility for logging, debugging, and
efficient data management.
