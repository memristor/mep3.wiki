Otvoriti fajl: (sudo)
/boot/firmware/usercfg.txt


Dodati sledece linije:
#CAN bus
dtparam=spi=on
dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=25


--------------------------------------

Otvoriti fajl: (sudo)
/boot/firmware/syscfg.txt


Dodati liniju:
dtparam=spi=on


-----------------------------------

Napraviti skriptu pod imenom npr 
canbus_launch
 koja sadrzi:

sudo ip link set can0 type can bitrate 500000 sjw 3
sudo ip link set up can0


------------------------

RESTARTOVATI PI!!!
Nakon restarta pokrenuti skriptu:
./canbus_launch


Pokrenuti komandu ifconfig i treba da se pojavi 
can0
 u listi.

Korisno je instalirati 
can-utils
:
sudo apt install can-utils
I proveri da li je na prilagodnoj kristal 16 MHz ili 8, ovo je podesavanje za 16