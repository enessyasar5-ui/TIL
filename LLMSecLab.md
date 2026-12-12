today i started a security project about llm servers (ollama) and ended up learning more docker and linux than security honestly.

the thing that suprised me the most is ollama has no password. i just opened 127.0.0.1:11434/api/tags in the browser and it showed me the model, no login nothing. and the same api can also delete models. so if the port is open to the network anyone can use it or wipe it. this is basically the reason i picked this project.

learned that 127.0.0.1 means only my own pc can reach it and 0.0.0.0 would open it to the whole wifi. before i thought they were kind of the same. for a security lab i want it closed and only open it when im testing.

docker volume thing finally made sense. the model is like 400mb and before it disappeared everytime i removed the container, turns out you need a volume so it stays. now i dont download it again every restart.

also i was using ollama/ollama:latest and changed it to 0.40.19. if i use latest it can silently become a new version later and my stuff might not work the same, pinning it keeps it stable.

my laptop has 16gb ram but inside wsl free -h only showed like 7.6. wsl takes half by default. made a .wslconfig file with memory=12gb to give it more.

and the most annoying one, my .sh scripts wouldnt run. it was because i edit the files on windows and windows saves line endings differently (crlf) and the linux shell chokes on the \r. sed -i 's/\r$//' on the file fixes it. gonna remember this one.

today i built the attacker container and learned i cant use the official ollama python library for it. the library is polite. it cleans up my request and wont send a broken one. but an attack is broken on purpose. a giant prompt. a weird path in the url. hundreds of requests at once. so the attacker speaks raw http with httpx while the normal client keeps the friendly library. attacking means dropping one level down so nothing stops me from sending garbage.

also docker compose profiles finally clicked. i dont want the attacker starting every time i bring the lab up. i put it under a profile called attack so it only runs when i ask with --profile attack. the traffic client already used the same trick. the dangerous parts stay off until i turn them on myself.

- on an llm server the cost is in the tokens, not the request count. 4 long requests made a normal chat go from 2.5 s to about 40 s, rate limit let all of them in.

- this problem isnt new, owasp calls it unbounded consumption. i only measured it in my own lab.

- one run is an anecdote. run it at least 5 times.

- run experiments plugged in. on battery my laptop was about 2x slower and i got "2 minutes" instead of 40 s.

- denial of wallet: if you pay per token, the attacker doesnt take your site down, they just make the bill huge.

- run sync before wsl --shutdown. i lost git objects once.

- a key that was ever pushed to a public repo is leaked. deleting history isnt enough, make a new one.

- "hi" is 30 tokens on qwen, the chat template adds a hidden system prompt.

- if the prompt is longer than num_ctx ollama doesnt refuse, it silently cuts it.

- pick the limit rule before looking at the results, otherwise you pick the number that looks good.

- my token budget didnt stop the expensive requests. the caps on num_predict and num_ctx did most of the work.

- ollama with parallel=1 does one request at a time, others wait in line.

- tcp keep-alive: empty "are you there" packet on a quiet connection. go sends it every 15 s by default.

- suricata -r file.pcap replays a recording, you can test a guess without running the lab.
