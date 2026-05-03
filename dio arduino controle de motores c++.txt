// Definição dos pinos dos motores
const int motorEsq = 6;   // PWM para motor esquerdo
const int motorDir = 5;   // PWM para motor direito
const int motorSerra = 7; // PWM para atuador de destruição

// Definição dos pinos dos botões
const int btnFrente = 9;
const int btnTras   = 8;
const int btnEsq    = 10;
const int btnDir    = 11;

//Definição dos pinos das liberações dos controladores
const int libmotor1 = 12;
const int libmotor2 = 13;

// Definição dos pinos do sensor ultrassônico
const int trigPin = 3;
const int echoPin = 2;

void setup() {
  // Configuração dos motores
  pinMode(motorEsq, OUTPUT);
  pinMode(motorDir, OUTPUT);
  pinMode(motorSerra, OUTPUT);

  // Configuração dos botões
  pinMode(btnFrente, INPUT_PULLUP);
  pinMode(btnTras, INPUT_PULLUP);
  pinMode(btnEsq, INPUT_PULLUP);
  pinMode(btnDir, INPUT_PULLUP);
  
  // Configuração das liberaçoes dos motores  
  pinMode (libmotor1, OUTPUT);
  pinMode (libmotor2, OUTPUT);
      
           

  // Configuração do sensor
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  Serial.begin(9600);
}

long medirDistancia() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  long duracao = pulseIn(echoPin, HIGH);
  long distancia = duracao * 0.034 / 2; // em cm
  return distancia;
}

void loop() {
  // Leitura dos botões
  bool frente = !digitalRead(btnFrente);
  bool tras   = !digitalRead(btnTras);
  bool esquerda = !digitalRead(btnEsq);
  bool direita  = !digitalRead(btnDir);

  // Controle de movimento
  if (frente) {
     digitalWrite(motorEsq, LOW);
     digitalWrite(motorDir, HIGH);
     digitalWrite(libmotor1,HIGH);
     digitalWrite(libmotor2,HIGH);
  } else if (tras) {
     digitalWrite(motorEsq, HIGH);
     digitalWrite(motorDir, LOW);
    digitalWrite(libmotor1, HIGH);
     digitalWrite(libmotor2,HIGH);
  } else if (esquerda) {
     digitalWrite(motorDir, HIGH);
    digitalWrite(libmotor1, LOW);
     digitalWrite(libmotor2,HIGH);
  } else if (direita) {
     digitalWrite(motorDir, HIGH);
    digitalWrite(libmotor1, HIGH);
     digitalWrite(libmotor2,LOW);
  } else {
     digitalWrite(motorEsq, LOW);
     digitalWrite(motorDir, LOW);
  }

  // Controle do sensor e motor da serra
  long distancia = medirDistancia();
  Serial.println(distancia);

  if (distancia > 0 && distancia <= 15) {
    analogWrite(motorSerra, 255); // liga serra
  } else {
    analogWrite(motorSerra, 0);   // desliga serra
  }

  delay(50);
}