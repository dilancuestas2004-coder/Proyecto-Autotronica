# Proyecto-Autotronica
Diseño e implementación de un sistema electrónico de adquisición y registro de datos dinámicos del vehículo durante la conducción.

Código de Arduino
#include <Wire.h>
#include <SPI.h>
#include <SD.h>
#include <SoftwareSerial.h>
#include <TinyGPSPlus.h>
#include <Adafruit_MLX90614.h>
#include <RTClib.h>


#define AS5600_ADDR 0x36
#define BOTON_CERO 6
#define LED_CERO 7
#define PIN_SD 10

// GPS NEO-6M
SoftwareSerial GPS(3, 4);
TinyGPSPlus gps;

Adafruit_MLX90614 mlx;
RTC_DS3231 rtc;

float anguloAnterior = 0;
float anguloAcumulado = 0;

unsigned long ultimoGuardado = 0;

bool primeraLectura = true;
bool estadoAnteriorBoton = HIGH;
bool sdDisponible = false;


int leerAS5600() {

  Wire.beginTransmission(AS5600_ADDR);
  Wire.write(0x0E);

  if (Wire.endTransmission(false) != 0)
    return -1;

  Wire.requestFrom(AS5600_ADDR, 2);

  if (Wire.available() < 2)
    return -1;

  int alto = Wire.read();
  int bajo = Wire.read();

  return ((alto << 8) | bajo) & 0x0FFF;
}


// DIFERENCIA ANGULAR


float diferenciaAngular(float actual, float anterior) {

  float d = actual - anterior;

  if (d > 180) d -= 360;
  if (d < -180) d += 360;

  return d;
}

// GUARDAR DATOS EN MICROSD


void guardarDatos(
  DateTime ahora,
  float latitud,
  float longitud,
  bool gpsValido,
  float temperatura,
  const char* giro
) {

  if (!sdDisponible) return;

  File archivo = SD.open("GUARDa.CSV", FILE_WRITE);

  if (!archivo) {
    Serial.println(F("ERROR AL ABRIR SD"));
    return;
  }

  // ENCABEZADOS
  if (archivo.size() == 0) {

    archivo.println(
      F("FECHA;HORA;LATITUD;AMPLITUD;T_FRENO_°C;A_VOLANTE_°;GIRO_VOLANT")
    );
  }

  // FECHA
  if (ahora.day() < 10) archivo.print('0');
  archivo.print(ahora.day());
  archivo.print('/');

  if (ahora.month() < 10) archivo.print('0');
  archivo.print(ahora.month());
  archivo.print('/');
  archivo.print(ahora.year());

  archivo.print(';');

  // HORA
  if (ahora.hour() < 10) archivo.print('0');
  archivo.print(ahora.hour());
  archivo.print(':');

  if (ahora.minute() < 10) archivo.print('0');
  archivo.print(ahora.minute());
  archivo.print(':');

  if (ahora.second() < 10) archivo.print('0');
  archivo.print(ahora.second());

  archivo.print(';');

  // LATITUD Y LONGITUD
  if (gpsValido) {

    archivo.print(latitud, 6);
    archivo.print(';');
    archivo.print(longitud, 6);

  } else {

    archivo.print(';');
  }

  archivo.print(';');

  // TEMPERATURA DEL FRENO
  archivo.print(temperatura, 2);
  archivo.print(';');

  // ANGULO DEL VOLANTE
  archivo.print(anguloAcumulado, 2);
  archivo.print(';');

  // GIRO DEL VOLANTE
  archivo.println(giro);

  archivo.close();
}



void setup() {

  Serial.begin(9600);
  GPS.begin(9600);

  Wire.begin();

  pinMode(BOTON_CERO, INPUT_PULLUP);
  pinMode(LED_CERO, OUTPUT);

  digitalWrite(LED_CERO, LOW);

  Serial.println(F("INICIANDO SISTEMA VEHICULAR"));

  // INICIAR MLX90614
  if (!mlx.begin()) {

    Serial.println(F("ERROR MLX90614"));
    while (1);
  }

  Serial.println(F("MLX90614 DETECTADO"));

  // INICIAR DS3231
  if (!rtc.begin()) {

    Serial.println(F("ERROR DS3231"));
    while (1);
  }

  if (rtc.lostPower()) {

    rtc.adjust(DateTime(F(__DATE__), F(__TIME__)));
  }

  Serial.println(F("DS3231 DETECTADO"));

  // INICIAR MICRO
  Serial.println(F("INICIANDO MICROSD"));

  if (SD.begin(PIN_SD)) {

    sdDisponible = true;
    Serial.println(F("MICROSD DETECTADA"));

  } else {

    sdDisponible = false;
    Serial.println(F("ERROR MICROSD"));
  }

  // GPS
  Serial.println(F("GPS NEO-6M INICIADO"));

  // ENCABEZADO MONITOR SERIAL
  Serial.println(
    F("FECHA,HORA,LATITUD,AMPLITUD,TEMP_FRENO,ANGULO_VOLANTE,GIRO_VOLANT")
  );

//  Serial.println(F("PRESIONE D6 PARA CALIBRAR EL CERO"));

  ultimoGuardado = millis();
}



void loop() {

  // LEER GPS
  
  while (GPS.available()) {
    gps.encode(GPS.read());
  }

  // LEER AS5600

  int lectura = leerAS5600();

  if (lectura < 0) {
    return;
  }

  float angulo = lectura * 360.0 / 4096.0;

  // LEER PULSADOR Y CONTROLAR LED


  bool boton = digitalRead(BOTON_CERO);

  // LED ENCENDIDO SOLAMENTE MIENTRAS L PULSADOR ESTA PRESIONADO

  digitalWrite(LED_CERO, boton == LOW ? HIGH : LOW);

  // CALIBRAR AL PRESIONAR
  if (boton == LOW && estadoAnteriorBoton == HIGH) {

    anguloAcumulado = 0;
    anguloAnterior = angulo;

    primeraLectura = false;

    Serial.println(F("CERO CALIBRADO: 0 GRADOS"));
  }

  estadoAnteriorBoton = boton;


  // PRIMERA LECTURA
 

  if (primeraLectura) {

    anguloAnterior = angulo;
    primeraLectura = false;
  }


  // CALCULAR ANGULO


  float diferencia = diferenciaAngular(
    angulo,
    anguloAnterior
  );

  anguloAcumulado += diferencia;

  anguloAnterior = angulo;


  // DETERMINAR GIRO

  const char* giro;

  if (diferencia > 0.5) {

    giro = "DERECHA";

  } else if (diferencia < -0.5) {

    giro = "IZQUIERDA";

  } else {

    giro = "QUIETO";
  }

 
  // LEER TEMPERATURA

  float temperatura = mlx.readObjectTempC();


  // LEER FECHA Y HORA

  DateTime ahora = rtc.now();

   // LEER GPS

  bool gpsValido = gps.location.isValid();

  float latitud = 0;
  float longitud = 0;

  if (gpsValido) {

    latitud = gps.location.lat();
    longitud = gps.location.lng();
  }

 
  // MOSTRAR DATOS EN SERIAL
  // FECHA
  if (ahora.day() < 10) Serial.print('0');
  Serial.print(ahora.day());
  Serial.print('/');

  if (ahora.month() < 10) Serial.print('0');
  Serial.print(ahora.month());
  Serial.print('/');
  Serial.print(ahora.year());

  Serial.print(',');

  // HORA
  if (ahora.hour() < 10) Serial.print('0');
  Serial.print(ahora.hour());
  Serial.print(':');

  if (ahora.minute() < 10) Serial.print('0');
  Serial.print(ahora.minute());
  Serial.print(':');

  if (ahora.second() < 10) Serial.print('0');
  Serial.print(ahora.second());

  Serial.print(',');

  // LATITUD
  if (gpsValido) Serial.print(latitud, 6);

  Serial.print(',');

  // LONGITUD
  if (gpsValido) Serial.print(longitud, 6);

  Serial.print(',');

  // TEMPERATURA
  Serial.print(temperatura, 2);

  Serial.print(',');

  // ANGULO
  Serial.print(anguloAcumulado, 2);

  Serial.print(',');

  // GIRO
  Serial.println(giro);


  // GUARDAR CADA  SEGUNDOS


  if (millis() - ultimoGuardado >= 1000) {

    ultimoGuardado = millis();

    guardarDatos(
      ahora,
      latitud,
      longitud,
      gpsValido,
      temperatura,
      giro
    );
  }

  delay(50);
}
