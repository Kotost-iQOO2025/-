// C++ code
//
void setup()
{
  pinMode(7, INPUT);
  pinMode(8, OUTPUT);
  pinMode(9, OUTPUT);
  pinMode(10, OUTPUT);
  pinMode(11, OUTPUT);
  pinMode(12, OUTPUT);
  pinMode(13, OUTPUT);
}

void loop()
{
  if (digitalRead(7)==HIGH){
    int number = random(1, 7);
    digitalWrite(8, LOW);
    digitalWrite(9, LOW);
    digitalWrite(10, LOW);
    digitalWrite(11, LOW);
    digitalWrite(12, LOW);
    digitalWrite(13, LOW);

    if (number >= 1){
      digitalWrite(8, HIGH);
    }
    if (number >= 2){
      digitalWrite(9, HIGH);
    }
    if (number >= 3){
      digitalWrite(10, HIGH);
    }
    if (number >= 4){
      digitalWrite(11, HIGH);
    }
    if (number >= 5){
      digitalWrite(12, HIGH);
    }
    if (number >= 6){
      digitalWrite(13, HIGH);
    }
              
  }
}
