today i started a security project about llm servers (ollama) and ended up learning more docker and linux than security honestly.

the thing that suprised me the most is ollama has no password. i just opened 127.0.0.1:11434/api/tags in the browser and it showed me the model, no login nothing. and the same api can also delete models. so if the port is open to the network anyone can use it or wipe it. this is basically the reason i picked this project.

learned that 127.0.0.1 means only my own pc can reach it and 0.0.0.0 would open it to the whole wifi. before i thought they were kind of the same. for a security lab i want it closed and only open it when im testing.

docker volume thing finally made sense. the model is like 400mb and before it disappeared everytime i removed the container, turns out you need a volume so it stays. now i dont download it again every restart.

also i was using ollama/ollama:latest and changed it to 0.40.19. if i use latest it can silently become a new version later and my stuff might not work the same, pinning it keeps it stable.

my laptop has 16gb ram but inside wsl free -h only showed like 7.6. wsl takes half by default. made a .wslconfig file with memory=12gb to give it more.

and the most annoying one, my .sh scripts wouldnt run. it was because i edit the files on windows and windows saves line endings differently (crlf) and the linux shell chokes on the \r. sed -i 's/\r$//' on the file fixes it. gonna remember this one.

today i built the attacker container and learned i cant use the official ollama python library for it. the library is polite. it cleans up my request and wont send a broken one. but an attack is broken on purpose. a giant prompt. a weird path in the url. hundreds of requests at once. so the attacker speaks raw http with httpx while the normal client keeps the friendly library. attacking means dropping one level down so nothing stops me from sending garbage.

also docker compose profiles finally clicked. i dont want the attacker starting every time i bring the lab up. i put it under a profile called attack so it only runs when i ask with --profile attack. the traffic client already used the same trick. the dangerous parts stay off until i turn them on myself.
