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

# FINAL CALULATION
**ADAPTER SELECTION FOR DC MOTORr**\
DC MOTOR(BOT BASE)\
1 motor->12V->300mA\
2 motors->12V->600mA\
Factor of safety(FOS)=1.2\
600*1.2=7200mA
12V,1A->DC Adapter\

**TORQUE CALCULATION FOR DC MOTOR**\
Main board\
V1=25*25*0.4=250cm^3\
M1=250*1.2\
M1=300g\
Linkage 1\
V2=15*4.5*0.4=27cm^3\
M2=27*1.2=32.4g\
Linkage2\
V3=19*4.5*0.4=32.4cm^3\
M3=32.4*1.2=41.04g\
M4=mass of gripper+mass of toy+mass of 2 servos=57g+20g+110g=187g\
Total mass=M1+M2+M3+M4=300g+32.4g+41.04g+187g=560.44g\
mass on each motor=560.44/2=280.22g\
FOS=1.5\
F=FOS*m*g=0.28*1.5*9.81=4.12N\
T=F*r=4.12*0.04=0.16Nm\
Motor choosen->60rpm\

**ADAPTER SELECTION FOR SERVO MOTOR**\
Motors used=2\
Motor1->5v->600mA\
Motor2->5v->500mA\
FOS=1.5\
(600+500)*1.5=1650mA\
5V,2A DC adapter\

**TORQUE CALCULATION FOR SERVO MOTOR**\
servo1(linkage)\
total load=mass of toy+mass of gripper+mass of servo(other)=20+57+55=132g\
F=1.5*0.132*9.81=1.94N\
T(servo1)=f*r=1.94*0.19=0.36Nm\

servo2(gripper)\
total load=mass of toy=20g\
F=1.5*0.02*9.81=0.3N\
T(servo2)=f*r=0.3*0.07=0.021Nm











