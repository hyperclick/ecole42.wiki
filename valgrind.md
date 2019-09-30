# install
1. curl -fsSL https://rawgit.com/gcamerli/42brew/master/set.sh | zsh
2. open new terminal
3. brew install valgrind 

# run
valgrind --leak-check=full --leak-resolution=med ./<app_name>