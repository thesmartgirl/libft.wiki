Welcome to the libft wiki!

The reason for the rule **"You must use the command `ar` to create your library. Using the `libtool` command is forbidden"** likely stems from the purpose of your assignment or project.

Here’s why this restriction exists:

1. **`ar` is a low-level tool** specifically designed for creating static libraries (`.a` files). It is widely used in UNIX systems, and its use directly demonstrates a basic understanding of static library creation, which is important in learning systems programming.

2. **`libtool` is higher-level** and abstracts away a lot of the details involved in managing libraries, which is convenient but less instructive for someone learning how libraries work. `libtool` can handle both static and dynamic libraries, and it simplifies linking with shared libraries in certain systems.

3. **Learning Objective**: By using `ar`, you're manually working with the tool that directly creates static libraries, helping you understand how static linking works. Using `libtool` would obscure the details of how the static library is constructed, which might prevent you from fully grasping what's happening behind the scenes.

4. **Cross-platform Consistency**: `libtool` can behave differently across platforms, while `ar` is more standardized for creating static libraries on UNIX-like systems. Ensuring you use `ar` means your solution will work consistently across systems like Linux, macOS, and BSD without unintended side effects.

### Example of Using `ar` (from your Makefile):
```makefile
$(NAME): $(OBJS)
	@ar rcs $(NAME) $(OBJS)
```
- **`ar`**: This command is used to create, modify, and extract from archives (i.e., static libraries). In this case, it creates the `libft.a` library.
- **`r`**: Replaces or adds the object files in the archive.
- **`c`**: Tells `ar` to create the archive if it doesn’t exist.
- **`s`**: Creates an index for the archive, which is helpful for faster symbol lookups.

### Why `libtool` Is Forbidden:
Using `libtool` hides some of the complexity behind working with libraries, making it easier to manage both static and shared libraries. However, this would reduce the educational value of manually creating a static library using `ar`, which is likely part of the project's objective.