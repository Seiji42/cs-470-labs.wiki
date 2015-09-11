winger42@hiking:~/Documents/470Labs/bzrflag$ telnet localhost 330963 
telnet: port 330963 out of range 
winger42@hiking:~/Documents/470Labs/bzrflag$ telnet localhost 33963 
Trying ::1... 
Trying 127.0.0.1... 
Connected to localhost. 
Escape character is '^]'. 
bzrobots 1 
agent 1 

speed 1 
ack 9.16703796387 speed 1 
fail Invalid parameter(s) 
fail 

speed 1 1 
ack 16.6556580067 speed 1 1.0 
ok 

angvel 1 1 
ack 25.9993610382 angvel 1 1.0 
ok 

shoot 1 
ack 32.8473930359 shoot 1 
ok 

teams 
ack 56.1118371487 teams 
begin 
team green 10 
team red 10 
end 

obstacle 
fail invalid command 

obstacles 
ack 65.3119029999 obstacles 
begin 
obstacle 150.0 150.0 150.0 90.0 90.0 90.0 90.0 150.0 
end 

flags 
ack 80.728292942 flags 
begin 
flag green none 200.0 0.0 
flag red none -200.0 0.0 
end 

shots 
ack 86.0022621155 shots 
begin 
end 

mytanks 
ack 104.248729944 mytanks 
begin 
mytank 0 green0 alive 10 0 -                            235 -9 2.16691687316 -0.0 0.0 0 
mytank 1 green1 alive 10 -0.003354 -                            104 23 -2.2472451891 -15.6506949329 -19.4950185462 1
.0 
mytank 2 green2 alive 10 0 -                            189 5 -1.44252991585 0.0 -0.0 0 
mytank 3 green3 alive 10 0 -                            200 -10 -2.95243556572 -0.0 -0.0 0 
mytank 4 green4 alive 10 0 -                            199 15 1.10107049069 0.0 0.0 0 
mytank 5 green5 alive 10 0 -                            166 21 -1.91461225401 -0.0 -0.0 0 
mytank 6 green6 alive 10 0 -                            178 -22 1.63470236187 -0.0 0.0 0 
mytank 7 green7 alive 10 0 -                            242 -27 2.62362902703 -0.0 0.0 0 
mytank 8 green8 alive 10 0 -                            216 11 -2.26724306347 -0.0 -0.0 0 
mytank 9 green9 alive 10 0 -                            199 0 0.0615401344341 0.0 0.0 0 
end 

othertanks 
ack 107.977710009 othertanks 
begin 
othertank red0 red alive - -201.89466849 26.2653907556 0.632753281675 
othertank red1 red alive - -192.426533757 19.6373246088 -0.440606168568 
othertank red2 red alive - -217.057095393 -43.5063864288 2.23030508211 
othertank red3 red alive - -246.932282646 42.2169049073 -2.16902127725 
othertank red4 red alive - -172.310382774 41.5992441255 0.949356766725 
othertank red5 red alive - -180.431950832 56.6647440096 -2.89142511199 
othertank red6 red alive - -167.249647374 15.5606566552 0.0769244531627 
othertank red7 red alive - -216.036279861 -8.35355557513 1.23902061873 
othertank red8 red alive - -242.575422989 -17.7153863224 -0.202654274176 
othertank red9 red alive - -171.197665245 -46.3640646262 0.442722899781 
end 

contants 
fail invalid command 

constants 
ack 125.585155964 constants 
begin 
constant team green 
constant worldsize 800 
constant tankangvel 0.785398163397 
constant tanklength 6 
constant tankradius 4.32 
constant tankspeed 25 
constant tankalive alive 
constant tankdead dead 
constant linearaccel 0.5 
constant angularaccel 0.5 
constant tankwidth 2.8 
constant shotradius 0.5 
constant shotrange 350 
constant shotspeed 100 
constant flagradius 2.5 
constant explodetime 5 
constant truepositive 1 
constant truenegative 1 
end 
