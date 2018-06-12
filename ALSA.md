# Enable capture on all microphones.


```
#!/bin/bash

if [ $# -eq 1 ]
then
	amixer -c $1 sset Mic,0 cap
	amixer -c $1 sset Mic,0 100%
else
	echo "Please specify card number."
fi
```
