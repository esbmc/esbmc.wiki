When reporting an issue you should always try to use [C-Reduce](https://embed.cs.utah.edu/creduce/). In Ubuntu, this is available on apt: `apt install creduce`


## Structure

The usual structure for you to run c-reduce is:

- `main.i` (file containing the issue)
- `test.sh` (script that will be executed by c-reduce)
- `esbmc` (binary that contains the issue)

## Generating a preprocessed file

To generate a `.i` from a `.c` file you should use the same compiler used by the language frontend i.e Clang 11

`clang -E main.c > main.i`

## Creating the script for c-reduce

You have to create a script that makes an exit core 0 if the failure that you want has happened. Examples at the Cookbook section

## Running

1. Ensure that `test.sh` have execution permission: `chmod +x test.sh`
1. Check if `esbmc` in on the path: `esbmc --help`
1. Based on your specs you should define the number of threads for creduce. In general 9 is a good value

Then run:

`creduce --n 9 test.sh main.i`

The original file will be saved as `main.i.orig` and after finishing the file `main.i` will contain the reduced program.

## Cookbook

Here are some scripts for common issues:

### Segmentation Fault, Abort and similar issues

You can get the result value of esbmc (`$?`) and wrap it into an `if` statement

```bash
#!/bin/bash
esbmc main.i
if [ $? -eq 139 ] # Segmentation fault
then
    exit 0
fi

exit 1
```