today i started a security project about llm servers (ollama) and ended up learning more docker and linux than security honestly.

the thing that suprised me the most is ollama has no password. i just opened 127.0.0.1:11434/api/tags in the browser and it showed me the model, no login nothing. and the same api can also delete models. so if the port is open to the network anyone can use it or wipe it. this is basically the reason i picked this project.

learned that 127.0.0.1 means only my own pc can reach it and 0.0.0.0 would open it to the whole wifi. before i thought they were kind of the same. for a security lab i want it closed and only open it when im testing.

docker volume thing finally made sense. the model is like 400mb and before it disappeared everytime i removed the container, turns out you need a volume so it stays. now i dont download it again every restart.

also i was using ollama/ollama:latest and changed it to 0.40.19. if i use latest it can silently become a new version later and my stuff might not work the same, pinning it keeps it stable.

my laptop has 16gb ram but inside wsl free -h only showed like 7.6. wsl takes half by default. made a .wslconfig file with memory=12gb to give it more.

and the most annoying one, my .sh scripts wouldnt run. it was because i edit the files on windows and windows saves line endings differently (crlf) and the linux shell chokes on the \r. sed -i 's/\r$//' on the file fixes it. gonna remember this one.

today i built the attacker container and learned i cant use the official ollama python library for it. the library is polite. it cleans up my request and wont send a broken one. but an attack is broken on purpose. a giant prompt. a weird path in the url. hundreds of requests at once. so the attacker speaks raw http with httpx while the normal client keeps the friendly library. attacking means dropping one level down so nothing stops me from sending garbage.

also docker compose profiles finally clicked. i dont want the attacker starting every time i bring the lab up. i put it under a profile called attack so it only runs when i ask with --profile attack. the traffic client already used the same trick. the dangerous parts stay off until i turn them on myself.

yesterday the first real results of the lab came in. 4 long requests made a normal chat go from 3 seconds to about 2 minutes, and the rate limit let all 4 through because 4 requests is nothing for it. a flood of 349 cheap requests burned about the same amount of tokens as those 4. so on an llm server the cost is in the tokens, not in how many requests you send. a normal rate limit is counting the wrong thing.

got some feedback on the project and it hurt a bit but it was right. this problem isnt new. owasp has it in their llm top 10 as llm10 unbounded consumption, and kong, azure and cloudflare already sell token based limits. so i cant say i found it. what i can say is i measured it in my own lab, and the gate after v1 is the part thats actually mine. i rewrote the start of the readme to say that.

also from the feedback: one run is an anecdote not a result. i need at least 5 runs with different seeds and show how much the numbers move, not just one number. and "0 false alarms" doesnt mean much when i tuned the suricata rules on the same fake users i tested them on. and suricata alerts on the expensive requests about 15 seconds late and i dont know why yet. better to write "dont know" than a guess that sounds smart.

learned the term denial of wallet. if a site pays openai or someone per token, an attacker doesnt need to take it down, they just make the bill huge. stuff like "summarize this link", rag or agents makes it worse because one small request from the user turns into a big one behind the scenes. and testing this on a real site that isnt mine is just a dos attack, so only on my own lab.

git lesson the hard way: i ran wsl --shutdown right after a commit and some git objects were left empty, the repo was broken. fixed it by fetching from github again. now i run sync before shutting wsl down.

cleaned up my github. there are no folders for repos and you cant make half a repo public, visibility is per repo. so i merged my 15 small school repos into one school-practice repo with git subtree, it puts each one in its own folder and keeps its history. the old ones are archived now.

and about secrets: if a key was ever pushed to a public repo, deleting it from the history later isnt enough. someone could have copied it already, or a fork still has the old history. the only real fix is making a new key on the provider side.
