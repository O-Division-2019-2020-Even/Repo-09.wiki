# Code
void setup() {

// put your setup code here to run once:

Serial.begin(9600);

pinMode(11,OUTPUT);    // 11 and 10 pinmode for tape dispenser

pinMode(10,OUTPUT); 

pinMode(9,OUTPUT);    // 9 and 8 pinmode for cutting mechanism

pinMode(8,OUTPUT);

 }
void loop() {

// put your main code here to run repeatedly

if(Serial.available()) {

char alpha=Serial.read();

if(char=='a') {                            // Enter a to turn ON the machine

digitalWrite(11,HIGH);

digitalWrite(10,LOW);

delay(10000);                            // Tape dispensed for 10 sec

digitalWrite(9,HIGH);

digitalWrite(8,LOW);

delay(3000);                           // Cutting process in 3 sec

digitalWrite(8,HIGH);

digitalWrite(9,LOW);

delay(1000);

}

else

{

digitalWrite(10,LOW);

digitalWrite(11,LOW);

digitalWrite(9,LOW);

digitalWrite(8,LOW);
}
}
}