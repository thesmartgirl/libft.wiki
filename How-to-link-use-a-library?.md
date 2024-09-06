The `-lft` option in the compilation command is used to link your program with the `libft.a` static library. Here’s how it works:

### Understanding `-lft`:

1. **Library Naming Convention**:
   - When you create a static library named `libft.a`, the `lib` prefix and the `.a` suffix are standard for static libraries in C.
   - The `-l` option is used by the compiler to link against a library. When you specify `-lft`, the compiler automatically looks for a file named `libft.a`.

2. **How It Works**:
   - The `-l` flag is followed by the name of the library **without** the `lib` prefix and `.a` suffix.
   - So, `-lft` tells the compiler to link with `libft.a`.

3. **Putting It All Together**:
   - When you run the command:

     ```bash
     cc -Wall -Wextra -Werror -I. main.c -L. -lft -o output_executable
     ```

   - `-L.` tells the compiler where to find the library (in this case, the current directory).
   - `-lft` tells the compiler to link with `libft.a`.

### Example in Context:

Let's say your directory structure looks like this:

```
/project
│
├── libft.a
├── libft.h
├── main.c
```

Your `main.c` file might look like this:

```c
#include "libft.h"

int main(void) {
    char c = 'A';
    if (ft_isalpha(c)) {
        // Do something
    }
    return 0;
}
```

To compile this, you would run:

```bash
cc -Wall -Wextra -Werror -I. main.c -L. -lft -o output_executable
```

- `-I.`: Tells the compiler to look for header files (like `libft.h`) in the current directory.
- `-L.`: Tells the linker to look for libraries (like `libft.a`) in the current directory.
- `-lft`: Links your program with `libft.a`.

After compiling, the resulting `output_executable` will be an executable program that uses your `libft` functions.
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