on linux there is jq https://www.baeldung.com/linux/jq-command-json 


On windows: 
λ printf "Time GetTimeStackState false" | ncat -C localhost 1337 | ./jq-win64.exe .

I put that on the desktop. 