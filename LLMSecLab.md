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

today was about measuring the gate instead of guessing. first i sent requests with known sizes through it and compared my guess with what ollama said it actually read. just "hi" is 30 tokens, because qwen's chat template secretly adds its own system prompt to every chat. so my guess was always a bit low on short chats. now it adds 30.

the other one: if a prompt is longer than num_ctx, ollama doesnt refuse it, it silently cuts it to about half of num_ctx. so ollama never reads more than num_ctx tokens and my guess shouldnt be bigger than that either. i didnt use "half" in the guess because my character counting can be off near the limit and then i would guess too low. too high is the safe side for a budget.

then i ran it in shadow mode, where it only writes down what it would block. normal users, a heavy user, the resource attack and a flood. the guess is now within a few % for normal chats. and i learned to write the rule for picking the budget before looking at the results (busiest minute of normal traffic + 20%), otherwise i would just pick the number that makes the attack look bad.

the surprising part: the budget would have stopped part of the flood but none of the 4 expensive requests. after the gate caps num_predict and num_ctx, those requests are cheap enough that per minute they cost less than my 2 normal users together. so the caps did the real work, not the budget. and all my fake users share one container ip, so the gate thinks theyre one person. a result that says "my idea didnt help here" is still a result.

small things: if you change docker-compose.yml while a run is going, the next compose command can recreate a container in the middle of it, so i waited until it was done. and ollama was running with parallel=1 the whole time, meaning it does one request at a time and everyone else waits in line. thats why one long request hurts everyone so much. tonight i'll test 2 and 4 to see if my numbers hold.


## tcp keep-alive (2026-12-11)

when a connection is open but nobody sends anything, tcp can send an empty "are you still there?" packet every so often and the other side answers with an ack. http has nothing to do with it, the operating system or the language does it. go does it every 15 s by default and ollama is written in go.

i found it by recording the lab network with tcpdump and reading the packets. a gap of exactly 15 s that keeps repeating means there is a timer somewhere.

suricata -r file.pcap plays a recording instead of live traffic, so i could cut packets out and test my guess without running the lab.
