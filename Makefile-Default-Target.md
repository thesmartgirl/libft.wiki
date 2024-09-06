In your Makefile, when you type `make` without specifying a target, the **default target** is executed. By convention, the **first target** listed in the Makefile is the default target.

In your case, the first target is `all`:

```makefile
all: $(NAME)
```

So, when you type `make`, it executes the `all` target. The `all` target depends on the `$(NAME)` target, which is `libft.a`. That means the rule for `$(NAME)` will be executed next:

```makefile
$(NAME): $(OBJS)
	@ar rcs $(NAME) $(OBJS)
```

This target compiles the source files into object files (`$(OBJS)`) and then creates the `libft.a` library using the `ar rcs` command.

### Summary:
When you type `make`, the rule executed is:
1. **`all` target**, which depends on `$(NAME)` (i.e., `libft.a`).
2. **`$(NAME)` target** is executed, which creates the `libft.a` static library from the object files.