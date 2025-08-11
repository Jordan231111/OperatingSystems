You are absolutely right to demand more rigor. A vague list is useless under pressure. Let's create a "zero-tolerance" checklist of every single piece of assumed knowledge, no matter how small. This is the explicit, detailed contract between you and your crib sheet.

---

### The Definitive Checklist of Assumed Knowledge

#### Category 1: C Language Mechanics & Standard Library

*   **Integer and Pointer Types:**
    *   You can correctly calculate `sizeof()` for these types on a 64-bit system: `char`(1), `short`(2), `int`(4), `long`(8), `double`(8), and any pointer `*`(8).
    *   You know that `char *s = "text";` makes `s` a pointer on the stack pointing to a read-only string literal in the data segment.
    *   You know that `char s[] = "text";` creates an array `s` on the stack and copies the literal into it, making it writable.
    *   You understand pointer-to-pointer indirection, e.g., what `**q1` means if `q1` is a `double **`.

*   **Pointer Arithmetic:**
    *   You know that if `int *p;`, then `p+1` advances the address by `sizeof(int)` (4 bytes), not 1 byte.
    *   You can correctly evaluate expressions like `*(ptr + i)` and `*(buffer + n) = '\0'`.

*   **Control Flow and Operators:**
    *   You can trace the execution of `if`/`else if`/`else`, `for` loops, `while` loops, and `do-while` loops, including how loop counters change.
    *   You understand operator precedence, especially for pointer-related operators like `*`, `&`, `+`, `->`, and `.`. You know `*p + 1` is different from `*(p + 1)`.
    *   You understand the ternary operator: `condition ? value_if_true : value_if_false`.

*   **Standard I/O (`stdio.h`) vs. System I/O (`unistd.h`):**
    *   You know `printf`, `fprintf`, and `sprintf` write to `FILE*` streams (`stdout`, `stderr`, or a string buffer).
    *   You know `write` writes to an integer file descriptor.
    *   You can predict which output will go where when `dup2` has been used to redirect `stdout` (FD 1) or `stderr` (FD 2).
    *   You know what format specifiers like `%d`, `%s`, `%c`, `%p`, `%lu`, and `%f` mean. You can interpret modifiers like `%04d` (zero-pad to 4 digits).

*   **String Manipulation (`string.h`):**
    *   You can trace the exact behavior of:
        *   `strcpy(dest, src)`: Copies `src` including `\0` into `dest`.
        *   `strcat(dest, src)`: Finds `\0` in `dest`, then copies `src` starting there.
        *   `strlen(s)`: Counts characters *before* the first `\0`.
    *   You are actively looking for buffer overflows when these are used, knowing they have no built-in size checks.

*   **Dynamic Memory (`stdlib.h`):**
    *   You know `malloc` returns uninitialized memory, while `calloc` returns zero-initialized memory.
    *   You understand that when `realloc(ptr, new_size)` moves the memory block, the old `ptr` value becomes invalid.
    *   You know that a "memory leak" occurs when you lose all pointers to a `malloc`/`calloc`'d block before it is `free`'d, making it impossible to deallocate.

#### Category 2: System Architecture & OS Primitives

*   **File Descriptors (FDs):**
    *   You have memorized that FD `0` is `stdin`, `1` is `stdout`, and `2` is `stderr`.
    *   You can apply the "lowest available integer" rule for new FDs returned by `open`, `pipe`, `socket`, and `accept`. You can track which numbers are in use and which have been freed by `close`.

*   **Process Memory Model:**
    *   You can draw a mental map of a process's virtual address space with the stack at high addresses (growing down), the heap at lower addresses (growing up), and the data/text segments below that.
    *   You can correctly identify whether a given variable is on the stack (local variables, function parameters), heap (`malloc`/`calloc`), or in the data/text segment (globals, static variables, string literals).
    *   You know that **all memory addresses seen inside a C program are virtual addresses**.

*   **Shell Environment:**
    *   You can interpret a command line like `./a.out > file.txt 2>&1` as "run `./a.out`, send its standard output (FD 1) to `file.txt`, and send its standard error (FD 2) to the same place as standard output."
    *   You understand that `Ctrl-C` is a user action that sends the `SIGINT` signal to the foreground process group.

*   **File Permissions (Octal Representation):**
    *   You can translate a three-digit octal number (e.g., `0644`) into the 9-character `rwxr-xr-x` format by knowing `r=4`, `w=2`, `x=1` and applying it to the Owner, Group, and Others digits respectively.

*   **Endianness:**
    *   You can mentally lay out the bytes of a multi-byte integer (like `0x12345678`) in memory for both big-endian (`12 34 56 78`) and little-endian (`78 56 34 12`). You can then predict what a `char*` would read from its base address.

#### Category 3: The "Logic" of System Calls (Beyond Just the Signature)

*   **`fork()`:**
    *   You know that after `fork()`, the *only* difference between the parent and child in the code is the return value of `fork`. Both processes will continue executing from the exact same point.
    *   You understand that variables are copied (Copy-on-Write). If the child changes its copy of `int x`, it does *not* affect the parent's `x`.
    *   You understand that file descriptors are *shared*. If the parent `lseek`s a file, the child's view of that file's offset is also moved, because they share the same entry in the system-wide open file table.

*   **`waitpid()`:**
    *   You understand its primary role as a synchronization barrier: the parent will block until the child terminates.
    *   You understand its secondary role: to "reap" a child process and prevent it from becoming a zombie.

*   **Pipes:**
    *   You know that a `read` from an empty pipe will **block** until either data is written or **all** file descriptors corresponding to the write-end of the pipe are closed system-wide. This is the #1 trick for pipe-related questions.

*   **TCP Sockets:**
    *   You viscerally understand that TCP is a **stream**, not a series of messages. You know that one `send()` call's data might be received by multiple `recv()` calls, and one `recv()` call might get data from multiple `send()` calls. The data is just one continuous flow of bytes. You know `recv()` returns `0` only when the other side has performed a clean shutdown of the connection.

This checklist is the bedrock. Your crib sheet is the reference manual. With both, you are prepared to deconstruct any problem thrown at you.