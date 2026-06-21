Hidaayat Jigalee
2526403738
TASK 1
1. What is the difference between int and float?
ANSWER: int stores whole numbers while float stores numbers with decimals.
2. What happens if you forget to write Serial.begin(9600) in setup()?
ANSWER: The serial monitor will not communicate with the Arduino. It will cause an error
3. Why does the output appears only once and not over and over?
ANSWER: This is because is inside the setup() function and this function runs only once.
TASK 2
1. Why do we put pinMode (LedPin, OUTPUT); inside setup() and not inside loop()?
ANSWER: Because it only needs to be runned once when the arduino starts.
2. What would happen if we removed both delay() calls?
ANSWER: The LED would switch ON and OFF  extremely fast.
3. If you wanted the LED to be ON for 3 seconds and OFF for half a second, which values would you change and to what?
ANSWER: “int onTime = 3000;
                   Int offTime = 500;
TASK 3
1. In your own words, explain what a parameter is?
ANWERS: A Parameter is a value passed into a function so that the function can use it while running.
2. Why is it useful to put repeating code into a function instead of writing it three times in loop()?
ANSWER: Because it makes code shorter , easier to read and reduce repetition .
3. Could you write blinkOnce without taking any parameter at all ?if yes, how would you make it blink at different speeds parameters?
ANSWER: Yes. You could use a global variable e.g “int blinkSpeed = 500 and change its value before calling the function.
TASK 4
1. What is the role of the line counter = -1:? What would happen without it?
ANSWER: The line decreases the counter by one after each loop iteration.
2. Rewrite the countdown to start from 7 instead of 5?
ANSWER: int counter = 7;
3. In your own words , what is the difference between setup() and a while loop?
ANSWER: setup() is a function that runs once when the Arduino starts and a while loop is a control structure that repeatedly executes code as long as its condition remains true.
TASK 5
1. Final work
 
int startValue = 5;
int ledPin = 7;
 
void flashLED (int times) {
  for(int i=0;i< times;i++){
    digitalWrite (7, HIGH);
    delay (250);
    digitalWrite (7, LOW);
    delay(250);
  }
}
 

void setup() {
  pinMode (7, OUTPUT);
  Serial.begin(9600);
  Serial.println("====Smart Countdown Starting=====");
 
  int count = 5;
  while (count > 0){
  Serial.print("Count: ");
  Serial.println(count);
 

flashLED(count);
delay(250);
count = count - 1;
  }
 
Serial.println("===== Countdown Complete=====");
}
 
void loop() {  }
 
2. Describe one bug or mistakes you ran into while writing this program and how you fixed.
ANSWER: Forgot to decrease the counter inside the while loop, causing it to run forever. I corrected it by adding “count = count – 1:
3. If you wanted the program to count down by 2 each step (5, 3, 1) instead of by 1, what would you change?
ANSWER: “count = count – 1” to “count = count – 2”
4. If you wanted the LED to stay ON for a final 5 seconds after  the countdown completes, where would you add this and what would the code look like?
ANSWER: “Serial.print(“===== Countdown Complete ====)”
                    digitalWrite(ledPin, HIGH);
                    delay(5000);
                    digitalWrite(ledPin, LOW);
