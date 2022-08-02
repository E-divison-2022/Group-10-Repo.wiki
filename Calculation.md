## Calculations:
**DC MOTOR(BOT BASE)**\
1 motor->12V->300mA\
2 motors->12V->600mA\
Factor of safety(FOS)=1.2\
600*1.2=7200mA
12V,1A->DC Adapter

**Torque calculation of DC motor**\
1.Main board:\
M1 = 1080g\
2.Linkage:\
M2=72g\
3.Gripper:\
M3 = 57g\
4.Motor:\
M4 = 2*300\
M4 = 600g\
5.Wheels:\
M5 = 0.9*128.61*2\
M5 = 232g\
Weight of toy:\
M6 = 10g\
M = M1+M2+M3+M4+M5\
M = 1456g\

Mass for each motor = 1456/2 = 728g

F = muxMxFOS\
F = 0.8*0.7*1.5
F = 0.8kg N

T = f*r\
T = 0.8*3.2\
T = 3kgcm\
Motor choosen->60rpm

**Torque calculation of servo motor**\
motors used=4\
s1\
t1=0.2x9.81x0.15x1.5\
t1=0.28kgcm\
s2\
t2=0.1x9.81x0.15x1.5\
t2=0.2kqcm\
s3\
t3=0.066x0.04x1.5x9.81\
t3=0.03kqcm\
t4=0.03kgcm

**Adapter calculation of servo motor**\
1 motor->5v->220mA\
4 motors->5v->880mA\
FOS=1.2\
1.2X880=1056mA\
5V,1A,DC Adapter\


