norminette -R CheckForbiddenSourceHeader

gcc -Wall -Wextra -Werror -o test test.c

setvbuf(stdout, NULL, _IONBF, 0);

#!/bin/zsh