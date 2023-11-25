### Dit is een pagina over mijn ervaringen met de Arexx arduino robot

![Arexx AAR arduino robot](http://aquapoeder.nl/wp-content/uploads/robot1s.jpg)

Voor diegene die niet bekend zijn met processoren eerst even de origine inleiding  : 

   > Arduino is een open source singleboard microcontroller en
> ontworpen om elektronica en met name microprocessoren
> toegankelijker te maken in verschillende projecten.
>
> Een Arduino bord maakt gebruik van een Atmega processor.
> Arduino is in eerste instantie bedoeld voor kunstenaars, ontwerpers,
> hobbyisten en een ieder die geïntesseerd is om
> interactieve objecten te creëren. De Arduino hardware bestaat
> altijd uit een Atmel AVR processor met zowel digitale in- en
> uitgangen en analoge ingangen. Hiermee kan het Arduino
> bord signalen ontvangen van de omgeving en vervolgens kan
> het daar weer op reageren.
>
> In navolging van de AREXX ASURO robot, die programmeerbaar
> is in de programmeertaal C is er nu de AREXX Arduino
> Robot. De AAR Robot lijkt erg op de ASURO maar is veel eenvoudiger
> programmeerbaar dankzij de open source programmeertaal
> Arduino.

Een eerste stap is het aansluiten van de Robot 
zodat Windows de juiste USB driver kan installeren.<br>
Dank zij de 232 RL chip gaat dat goed in W10

![windows 232 driver ](http://aquapoeder.nl/wp-content/uploads/2023/11/driver1.jpg)

 De volgende stap was het installeren van een geschikte IDE
versie om de Atmel processor te benaderen.
<br>
 Op de Arduino download [pagina](https://www.arduino.cc/en/software/OldSoftwareReleases) vond ik de klassieke 1.0.6 versie en die heb ik geïnstalleerd.

![screen2](http://aquapoeder.nl/wp-content/uploads/screen2.jpg)

Na de installatie is het belangrijk om de juiste COM port in te stellen onder **Extra** > **Seriële poort** . <br>

![](http://aquapoeder.nl/wp-content/uploads/screen5.jpg)

Daar naast moet je de juiste processor in te stellen onder **Extra** > **Board** .<br>
Volgens de handleiding zou het gaan om de Duemilanove w 328 AU ;

![](http://aquapoeder.nl/wp-content/uploads/screen3.jpg)

Nu we klaar zijn met de installatie, kunnen we verder met het eerste programma.

### Eerste programma

Als je goed kijkt naar het schema, kun je zien dat er een LED is aangesloten op **D8**.<br>
Het is mogelijk om het basis programma 'Blink' om te zetten naar **D8**.

Kies daarvoor : **Bestand** > **Voorbeelden** > 01.**Basics** > **Blink**

![screen4](http://aquapoeder.nl/wp-content/uploads/screen4.jpg)

In het programma zetten we 3 waardes over naar 8 ;<br>
<code>
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin 13 as an output.
  pinMode(**8**, OUTPUT);
}
// the loop function runs over and over again forever
void loop() {
  digitalWrite(**8**, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);              // wait for a second
  digitalWrite(**8**, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);              // wait for a second
}
<br></code>

Sla het programma op via **Bestand** en **Opslaan als** .

Je kunt het programma nu naar het robot board versturen ( uploaden ) met **Bestand** > **Uploaden** of het **pijltje** icon.

![screen 6](http://aquapoeder.nl/wp-content/uploads/screen6.jpg)

Tijdens het uploaden knipperen er verschillende LEDjes op het board en daarna start het programma automatisch.<br>
Als het goed is, knippert er nu midden op het board een blauwe LED.

### Tweede programma

Een ander onderdeel van het board dat we kunnen testen zijn de Wielsensoren.
Deze worden actief als er licht valt door de gaatjes in de tandwielen die deel uit maken van het aandrijfmechanisme.<br>
In de onderstaande tekening kun je zien hoe de schakeling is opgebouwd ;

![schema 1](http://aquapoeder.nl/wp-content/uploads/schema1.jpg)

De aansluiting **WS_LEFT** is verbonden met pin **D3** van de microprocessor.<br>
We kunnen deze uitlezen door een kleine aanpassing aan het basis programma **DigitalReadSerial** .<br>
Je vind dit onder **Bestand** > **Voorbeelden** > **01.Basics** > **DigitalReadSerial**

<code>/*
  DigitalReadSerial
 Reads a digital input on pin **3**, prints the result to the serial monitor 
  This example code is in the public domain.
 */<br>
// digital pin **3** has a pushbutton attached to it. Give it a name:<br>
int pushButton = **3**;
// the setup routine runs once when you press reset:<br>
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
  // make the pushbutton's pin an input:
  pinMode(pushButton, INPUT);
}
// the loop routine runs over and over again forever:
void loop() {
  // read the input pin:
  int buttonState = digitalRead(pushButton);
  // print out the state of the button:
  Serial.println(buttonState);
  delay(10);        // delay in between reads for stability
}
</code>

In het programma zetten we de waarde 2 over naar **3** zoals in de bovenstaande tekst.

Sla het programma op via **Bestand** en **Opslaan als** .

Upload het programma nu naar het robot board met **Bestand** > **Uploaden** of het **pijltje** icon.

Start de Seriële monitor via **Extra** en **Seriële-monitor** .

![screen 7](http://aquapoeder.nl/wp-content/uploads/screen7.jpg)

Draai nu rustig aan het linker wiel.
Op het moment dat de sensor actief wordt, brandt er een rode LED en veranderd de waarde in de monitor van 0 naar 1.

Het zelfde programma kan ook gebruikt worden om de rechter Wiel-sensor te testen.
Verander in het programma de 3 terug in een 2 en herhaal de vervolgstappen.

### Derde onderdeel

Een ander onderdeel van het board dat we kunnen testen is de lijnvolg-schakeling.
Deze bevind zich aan de voorzijde van de print en bestaat uit een rode LED met
links en rechts daarvan een lichtgevoelige sensor. Deze sensoren kunnen gebruikt
worden om de hoeveelheid gereflecteerd rood licht te bepalen.<br>
In het onderstaande schema kun je terug zien hoe de schakeling is opgebouwd ;<br>
<br>
![Schema 2](http://aquapoeder.nl/wp-content/uploads/schema2.jpg)
<br>
De aansluiting **LED_LS** is verbonden met pin **D7** van de microprocessor.<br>
We kunnen de rode LED testen door het eerder gebruikte programma Blink
aan te passen zodat het pin 7 hoog ( HIGH ) of laag ( LOW ) te maken.
Het programma komt er dan zo uit te zien ;<br>
<code>
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin 7 as an output.
  pinMode(7, OUTPUT);
}<br>
// the loop function runs over and over again forever
void loop() {
  digitalWrite(7, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);              // wait for a second
  digitalWrite(7, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);              // wait for a second
}<br>
</code>
Sla het programma op via **Bestand** en **Opslaan als** .

Upload het programma nu naar het robot board met **Bestand > Uploaden** of het pijltje icon.

Een ander deel van deze schakeling kunnen we testen door het uitlezen van de lichtsensoren.<br>
De aansluiting van linker sensor ( LIJN_SEN1 ) is verbonden met pin A6 van de microprocessor.<br>
We kunnen deze uitlezen door het vorige programma te combineren met het basis programma '**AnalogReadSerial**' ;<br>
<code>
// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
  pinMode(7, OUTPUT);  
}
void loop() {
  digitalWrite(7, HIGH);  
  // read the input on analog pin A6:
  int sensorValue = analogRead(A6);  
  // print out the value you read:
  Serial.println(sensorValue);
  delay(10);        // delay in between reads for stability
}
</code>

Sla het programma op via **Bestand** en **Opslaan** als 'Arexx_line_drive1'

Upload het programma nu naar het robot board met **Bestand** > **Uploaden** of het pijltje icon.<br>
Om de waarde uit te lezen, dien je de Seriële monitor te starten.
Door onder de sensor een blaadje met daarop een lijn heen en weer te bewegen, kun je de waarde beïnvloeden.

