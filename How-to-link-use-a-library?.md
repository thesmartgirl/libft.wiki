The issue you're encountering with the linker comes from how the `-lft` and `-L` flags are used in your command.

### Explanation of the Flags:
- **`-lft`**: This tells the compiler to link against a library called `libft.a`. The `-l` option looks for `lib<name>.a` by default, so `-lft` tells the linker to search for `libft.a` during the linking process.
- **`-L.`**: This tells the linker to add the current directory (`.`) to the list of directories it searches for libraries. Without the `-L.` flag, the linker may not know where to find `libft.a`, unless it's in a standard system library path (like `/usr/lib` or `/usr/local/lib`).

### Why the First Command Fails:
```bash
cc -Wall -Wextra -Werror main_test_strings.c -lft
```
- In this case, you're telling the compiler to link against `libft.a` using `-lft`, but you haven't specified where to look for this library. Unless `libft.a` is located in one of the standard library paths (which is unlikely if it's in the current directory), the linker will fail to find it and throw an error.

### Why the Second Command Works:
```bash
cc -Wall -Wextra -Werror main_test_strings.c -lft -L.
```
- The `-L.` flag tells the linker to look in the current directory (`.`) for the `libft.a` library. This allows the linker to find the library and link it properly, so the command works without issues.

### Solution:
To ensure the compiler finds your `libft.a` library, you should always specify the directory where the library is located using the `-L` flag. If `libft.a` is in the current directory, use `-L.`. If it's in another directory (e.g., `libs/`), you'd specify it like this:
```bash
cc -Wall -Wextra -Werror main_test_strings.c -lft -L/path/to/libs
```

In your case, using `-L.` in the second command ensures that the linker searches in the current directory, where `libft.a` likely resides, and thus it succeeds.

The reason why the following command:

```bash
cc -Wall -Wextra -Werror -lft -L. main_test_strings.c
```

fails with the `collect2.exe: error: ld returned 5 exit status` error is due to the **order of arguments** in your command.

### Explanation of Argument Order:
The linker in GCC (and most C compilers) processes files and libraries in the order they appear on the command line. When you specify a library (using `-lft`), it expects all the object files that need symbols from that library to have already been compiled or processed.

- In your command, `-lft` appears **before** the source file `main_test_strings.c`. This means that the linker tries to link the `libft.a` library **before** it has processed `main_test_strings.c`. As a result, the symbols from `main_test_strings.c` are not yet available, leading to the linker being unable to resolve certain references, and hence the failure.

### Correct Order:
You need to place the source file before the library in the command so that the linker processes the source file first and resolves any symbols with the library afterward.

```bash
cc -Wall -Wextra -Werror main_test_strings.c -lft -L.
```

### Why This Works:
- `main_test_strings.c`: The compiler first processes and compiles this source file.
- `-lft -L.`: The linker then looks in the current directory (`.`) for `libft.a` and links the necessary symbols from it.

### Summary:
In GCC (or `cc`), the **source files** should come **before the library** in the command line so that the linker can resolve the symbols correctly. By swapping the order, the command should work without errors.