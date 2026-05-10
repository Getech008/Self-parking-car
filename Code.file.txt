#define FL_EN  3
#define FL_IN1 2
#define FL_IN2 4
#define FR_EN  5
#define FR_IN1 7
#define FR_IN2 8
#define BL_EN  6
#define BL_IN1 A0
#define BL_IN2 A1
#define BR_EN  9
#define BR_IN1 A2
#define BR_IN2 A3

#define TRIG_PIN 12
#define ECHO_PIN 11

#define DRIVE_SPEED   60
#define SLIDE_SPEED   70
#define LEFT_TRIM     50

#define GAP_DIST      25
#define GAP_TIME_MS   1200

// How long to reverse back to centre in the gap (tune this)
#define REVERSE_MS    600

bool done = false;

void stopCar() {
  analogWrite(FL_EN, 0); analogWrite(FR_EN, 0);
  analogWrite(BL_EN, 0); analogWrite(BR_EN, 0);
  digitalWrite(FL_IN1,LOW); digitalWrite(FL_IN2,LOW);
  digitalWrite(FR_IN1,LOW); digitalWrite(FR_IN2,LOW);
  digitalWrite(BL_IN1,LOW); digitalWrite(BL_IN2,LOW);
  digitalWrite(BR_IN1,LOW); digitalWrite(BR_IN2,LOW);
}

void driveForward(int speed) {
  int L = constrain(speed + LEFT_TRIM, 0, 255);
  int R = speed;
  digitalWrite(FL_IN1, HIGH); digitalWrite(FL_IN2, LOW);
  analogWrite(FL_EN, L);
  digitalWrite(FR_IN1, HIGH); digitalWrite(FR_IN2, LOW);
  analogWrite(FR_EN, R);
  digitalWrite(BL_IN1, LOW);  digitalWrite(BL_IN2, HIGH);
  analogWrite(BL_EN, L);
  digitalWrite(BR_IN1, HIGH); digitalWrite(BR_IN2, LOW);
  analogWrite(BR_EN, R);
}

void driveBackward(int speed) {
  int L = constrain(speed + LEFT_TRIM, 0, 255);
  int R = speed;
  digitalWrite(FL_IN1, LOW);  digitalWrite(FL_IN2, HIGH);
  analogWrite(FL_EN, L);
  digitalWrite(FR_IN1, LOW);  digitalWrite(FR_IN2, HIGH);
  analogWrite(FR_EN, R);
  digitalWrite(BL_IN1, HIGH); digitalWrite(BL_IN2, LOW); // flipped
  analogWrite(BL_EN, L);
  digitalWrite(BR_IN1, LOW);  digitalWrite(BR_IN2, HIGH);
  analogWrite(BR_EN, R);
}

// FIX — flipped diagonal pairs so it slides RIGHT correctly
void slideRight(int speed) {
  int L = constrain(speed + LEFT_TRIM, 0, 255);
  int R = speed;

  digitalWrite(FL_IN1, LOW);  digitalWrite(FL_IN2, HIGH); // FL backward
  analogWrite(FL_EN, L);

  digitalWrite(FR_IN1, HIGH); digitalWrite(FR_IN2, LOW);  // FR forward
  analogWrite(FR_EN, R);

  digitalWrite(BL_IN1, LOW);  digitalWrite(BL_IN2, HIGH); // BL backward (remember BL is flipped)
  analogWrite(BL_EN, L);

  digitalWrite(BR_IN1, LOW);  digitalWrite(BR_IN2, HIGH); // BR backward
  analogWrite(BR_EN, R);
}

int getDistance() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  long duration = pulseIn(ECHO_PIN, HIGH, 30000);
  if (duration == 0) return 999;
  return (int)(duration * 0.034 / 2);
}

void setup() {
  pinMode(FL_EN,OUTPUT); pinMode(FL_IN1,OUTPUT); pinMode(FL_IN2,OUTPUT);
  pinMode(FR_EN,OUTPUT); pinMode(FR_IN1,OUTPUT); pinMode(FR_IN2,OUTPUT);
  pinMode(BL_EN,OUTPUT); pinMode(BL_IN1,OUTPUT); pinMode(BL_IN2,OUTPUT);
  pinMode(BR_EN,OUTPUT); pinMode(BR_IN1,OUTPUT); pinMode(BR_IN2,OUTPUT);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  delay(3000);
}

void loop() {
  if (!done) {

    // PHASE 1 — scan forward for gap
    bool gapOpen = false;
    unsigned long gapStart = 0;

    while (true) {
      driveForward(DRIVE_SPEED);
      int dist = getDistance();

      if (dist > GAP_DIST) {
        if (!gapOpen) {
          gapOpen  = true;
          gapStart = millis();
        } else if (millis() - gapStart >= GAP_TIME_MS) {
          stopCar();
          delay(300);
          break;
        }
      } else {
        gapOpen  = false;
        gapStart = 0;
      }
      delay(50);
    }

    // PHASE 2 — reverse back to centre of gap
    driveBackward(DRIVE_SPEED);
    delay(REVERSE_MS);
    stopCar();
    delay(300);

    // PHASE 3 — slide into gap
    slideRight(SLIDE_SPEED);
    delay(2000);
    stopCar();

    done = true;
  }
}
