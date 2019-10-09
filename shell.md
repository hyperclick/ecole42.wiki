#!/bin/bash
#!/bin/zsh

echo -e '\033[0mTesting validity a Hundred Times in a range from 0 to 4'

ERR=0
for i in range {1..99}
	do 
		ARG=`ruby -e "puts (0..4).to_a.shuffle.join(' ')"`
		RET=`./push_swap $ARG | ./checker $ARG`
		if [ "$RET" != "OK" ];
			then
			((ERR++))
			echo -en '\033[0;31m▓\033[0;0m'
		else
			echo -en '\033[0;32m▓\033[0;0m'
		fi
done