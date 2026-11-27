# Speed-Control-Of-Dc-Motor-Using-Pwm

# Date: 27/11/2026
# Name:Jegan P
# reg no: 212225240061

# Aim:
    Speed Control Of Dc Motor Using Pwm

### Algorithm: 
    Speed Control of DC Motor Using PWM

1. Start the program.
2. Declare digital pin 9 as the motor control pin and A0 as the analog input pin.
3. Initialize serial communication at 9600 baud rate.
4. Set the motor pin as OUTPUT and the analog pin as INPUT.
5. Read the analog value from the potentiometer using `analogRead(A0)`.
6. Map the analog input value (0–1023) into a PWM value (0–255).
7. Add a delay of 100 milliseconds.
8. Display the PWM speed value in the Serial Monitor.
9. Send the PWM value to the motor using `analogWrite()`.
10. Repeat steps 5–9 continuously to control the motor speed.
11. Stop.

# Program
```
int MPin = 9;   //motor pin
int Analog = A0;  // Analog Input
int Ainp = 0; // Read analog input, initialized to zero  
  
void setup()
{
  
  Serial.begin(9600);
  pinMode(MPin, OUTPUT);
  pinMode(Analog, INPUT);
}

void loop()
{

Ainp = analogRead(A0);

int Speed = map(Ainp, 0, 1024, 0, 255);
delay(100);
Serial.println(Speed);
analogWrite(MPin, Speed);  

}
```
# Output

<img width="961" height="587" alt="Screenshot 2026-11-27 080718" src="https://github.com/user-attachments/assets/36461d1b-51be-4bc1-83fe-cd4231703b9f" />


# Result
Thus, the Speed Control Of Dc Motor Using Pwm is created and verified.
