<img src="nullmalloc-banner.svg" alt="Sami aka NullMalloc: 42 Nice student, CompTIA Security+, pentester in training" width="100%"/>

I want to break systems for a living. So first, I'm learning how they're built, one `malloc` at a time.

The name? It's the bug I check for the most: `malloc` returning `NULL`.

```gdb
(gdb) bt
#0  get_next_line (int fd)                      at 42/rank1.c    <- running
#1  ft_printf (score=100, live_mod="octal")     at 42/rank1.c
#2  libft (score=100, functions=43)             at 42/rank0.c
#3  piscine (status=ADMITTED)                   at 42/nice.c
#4  main (int argc, char **argv)                at sami.c
(gdb) info certs
CompTIA Security+    CERTIFIED
(gdb) continue
next: PJPT -> CPTS (Hack The Box) -> OSCP
```

| Project | What it is | Score |
|---|---|---|
| [libft](https://github.com/NullMalloc/libft) | 43 libc functions rewritten from scratch | ✅ 100 |
| [ft_printf](https://github.com/NullMalloc/ft_printf) | `printf` from scratch: variadic args, recursion, raw `write` | ✅ 100 |
| get_next_line | reading a file line by line, with a `static` buffer | 🔨 in progress |

[Security+ (verify)](https://cp.certmetrics.com/comptia/en/public/verify/credential/b4fd7baed9d5474e8b6815ba6344bdc2) · [TryHackMe](https://tryhackme.com/p/NULLMALLOC)

```
==42== HEAP SUMMARY:
==42==     in use at exit: 0 bytes in 0 blocks
==42== All heap blocks were freed -- no leaks are possible
```
