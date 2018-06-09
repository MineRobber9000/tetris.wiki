## Step 1: Find an address

If a jump goes somewhere, or if we leave off somewhere, you can start there. If you know an address exists, you can do that address too.

## Step 2: Disassemble

Use `gbdis` (from [my fork of gbdisasm](https://github.com/MineRobber9000/gbdisasm)).

```
    ./gbdis --offset <address> < baserom.gb | less
```

Copy the ASM code (up to a `ret` or whatever) and put it in `src/main.asm` (in a `SECTION` with the correct ROM location unless you're starting off at where we left off).

Replace jr targets with `.jr<num>` when you start, and default labels should be `Unknown<address>`.

## Step 3: Check

Run the following:

```
    make
    make verify
```

If it errors, something isn't matching up. Check where you put the code, what the code is, etc.

## Step 4: Submit

File a PR. Hopefully it will be assigned to a project. If we have issues, we'll ask you about it. Eventually, the PR should be accepted and merged.