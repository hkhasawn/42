*This activity has been created as part of the 42 curriculum by hkhasawn.*

# get_next_line

## Description
The **get_next_line** project consists of writing a function that returns a line read from a file descriptor.  
Calling this function repeatedly allows reading a file (or standard input) **line by line**, until the end of file is reached.

This project introduces the concept of **static variables** in C and focuses on efficient reading, correct memory management, and handling multiple buffer sizes.

### Compilation
The project must compile with the following flags:
```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c
