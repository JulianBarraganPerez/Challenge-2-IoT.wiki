Documentación del Proyecto: Sistema de Control de Incubadora Inteligente
1. Resumen General
1.1 Motivación
El control preciso de la temperatura y humedad es crucial para garantizar la estabilidad de los recién nacidos en incubadoras. El proyecto aborda esta necesidad mediante un sistema automatizado que monitorea las condiciones del ambiente y del bebé, controlando un humidificador y mostrando datos en una pantalla LCD. Además, el sistema permite monitorear las condiciones a través de una interfaz web.

1.2 Justificación
El sistema propuesto garantiza un control eficiente de las condiciones del ambiente en la incubadora, lo cual es esencial para el bienestar de los recién nacidos. La automatización de estas funciones mejora la precisión y reduce la intervención manual.

1.3 Estructura de la Documentación
Resumen General
Solución Propuesta
Configuración Experimental
Autoevaluación del Protocolo de Pruebas
Conclusiones y Trabajo Futuro
Anexos
2. Solución Propuesta
2.1 Arquitectura Propuesta
Se propone una arquitectura modular que comprende los siguientes componentes:

Sensores DHT11 y Dallas: Monitorean la temperatura y la humedad dentro de la incubadora y la temperatura del bebé.
Módulo de Control (ESP32): Controla los sensores y el relé del humidificador, además de servir una interfaz web para el monitoreo remoto.
Pantalla LCD I2C: Muestra las lecturas en tiempo real.
Interfaz Web: Permite el monitoreo y control remoto de las condiciones de la incubadora.
Diagrama de bloques:

lua
Copiar código
Sensor DHT11 ----+
                 |
Sensor Dallas    |--- ESP32 (Control y procesamiento) --- Interfaz Web
                 |
Pantalla LCD ----+
2.2 Desarrollo Teórico Modular
2.2.1 Criterios de Diseño
Seguridad: Las lecturas del sensor del bebé deben estar en un rango seguro (36.5°C - 37.5°C).
Fiabilidad: El sistema debe reaccionar inmediatamente a cambios en las condiciones.
Simplicidad: Utilizar una interfaz web para un monitoreo remoto simple.
2.2.2 Diagrama de Flujo General
El flujo general incluye los siguientes pasos:

Inicialización del sistema.
Lectura de sensores.
Evaluación de condiciones de seguridad.
Activación/desactivación del humidificador según las condiciones.
Actualización de la pantalla LCD.
Respuesta a solicitudes desde la interfaz web.
2.2.3 Diagrama de Flujo de Cada Módulo
Módulo de control del humidificador:

rust
Copiar código
Inicio -> Leer sensores -> Evaluar condiciones -> Encender/Apagar humidificador -> Fin
Módulo de interfaz web:

rust
Copiar código
Inicio -> Recibir solicitud HTTP -> Evaluar acción (encender/apagar humidificador) -> Responder con HTML -> Fin
3. Configuración Experimental
3.1 Entorno
El sistema se probó en una configuración simulada, utilizando sensores de temperatura y humedad conectados al ESP32, con el humidificador controlado por un relé. El sistema fue validado tanto en un entorno físico como a través de la interfaz web.

3.2 Resultados
Las pruebas demostraron que:

El sistema responde de manera efectiva a los cambios en temperatura y humedad.
El control remoto vía la interfaz web funciona de manera estable.
La pantalla LCD actualiza los datos en tiempo real.
3.3 Análisis
El sistema logró mantener la temperatura y humedad dentro de los rangos establecidos, mejorando la estabilidad de las condiciones ambientales dentro de la incubadora.

4. Autoevaluación del Protocolo de Pruebas
El protocolo de pruebas abarcó:

Pruebas de sensores: Verificación de la exactitud de las lecturas.
Pruebas de control: Evaluación del encendido/apagado del humidificador.
Pruebas de la interfaz web: Confirmación del correcto control y monitoreo remoto.
El sistema se comportó según lo esperado, aunque la precisión del sensor DHT11 fue una limitación a considerar.

5. Conclusiones y Trabajo Futuro
5.1 Conclusiones
El sistema alcanzó su objetivo de controlar y monitorear las condiciones dentro de una incubadora.
La automatización y la interfaz web facilitaron el monitoreo remoto, lo que contribuye a la mejora del cuidado de los neonatos.
5.2 Retos Presentados
Ajustes finos en el control del humidificador para reaccionar más rápidamente a cambios bruscos.
Mejora de la precisión de los sensores utilizados.
5.3 Trabajo Futuro
Implementación de una alerta vía email o notificaciones cuando las condiciones de seguridad no se cumplan.
Uso de sensores más precisos para un control más eficiente.
6. Anexos
6.1 Código Fuente Documentado

// Importar las librerías necesarias
#include <WiFi.h>                      // Conectar a la red Wi-Fi
#include "DHT.h"                       // Controlar el sensor DHT11 de temperatura y humedad
#include "LiquidCrystal_I2C.h"         // Controlar la pantalla LCD a través de I2C
#include <Wire.h>                      // Comunicación I2C
#include <OneWire.h>                   // Protocolo para el sensor de temperatura DS18B20
#include <DallasTemperature.h>         // Controlar el sensor de temperatura DS18B20

// Definir pines y tipo de sensor
#define DHTENCUB 4                     // Pin donde se conecta el DHT11
#define DHTYPE DHT11                   // Definir el tipo de sensor (DHT11)
#define ONE_WIRE_BUS 18                // Pin donde se conecta el sensor DS18B20

// Inicializar el sensor DHT y el bus OneWire
DHT dhtEncub(DHTENCUB, DHTYPE);
OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature sensors(&oneWire);

// Credenciales de la red Wi-Fi
const char* ssid = "German";
const char* password = "german00";

// Definir pantalla LCD (16x2) y pines de I2C
#define SDA 13                         // Pin SDA de I2C
#define SCL 14                         // Pin SCL de I2C
LiquidCrystal_I2C lcd(0x27, 16, 2);    // Dirección I2C de la pantalla LCD

// Configurar servidor web en el puerto 80
WiFiServer server(80);

// Variable para almacenar las solicitudes HTTP
String header;

// Variables auxiliares para controlar el estado de los pines
String output27State = "off";          // Estado inicial del GPIO 27

// Definir pines de salida
const int output27 = 27;               // Pin de salida 27 para el buzzer
const int relayPin = 21;               // Pin del relé (conectado al humidificador)

// Variables para control del tiempo
unsigned long currentTime = millis();
unsigned long previousTime = 0; 
const long timeoutTime = 2000;         // Tiempo de espera en milisegundos (2s)

// Duración del pulso del relé
const int relayPulseDuration = 500;    // Duración de 500ms para activar el relé

// Variable para rastrear el último estado del relé
bool lastRelayState = false;

void setup() {
  // Iniciar comunicación serie para depuración
  Serial.begin(115200);

  // Iniciar pantalla LCD
  Wire.begin(SDA, SCL);
  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("Starting...");
  delay(2000);

  // Iniciar sensores (DHT11 y DS18B20)
  dhtEncub.begin();
  sensors.begin();

  // Inicializar los pines de salida como LOW
  pinMode(output27, OUTPUT);
  pinMode(relayPin, OUTPUT);
  digitalWrite(output27, LOW);
  digitalWrite(relayPin, LOW); 

  // Conectarse a la red Wi-Fi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  // Imprimir la dirección IP local y comenzar el servidor web
  Serial.println("");
  Serial.println("WiFi connected.");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());
  server.begin();
}

void loop() {
  // Leer las temperaturas del sensor Dallas (DS18B20)
  sensors.requestTemperatures();

  // Obtener lecturas del sensor DHT11
  float H = dhtEncub.readHumidity();         // Humedad
  float T = dhtEncub.readTemperature();      // Temperatura del incubador

  // Obtener temperatura del bebé desde el DS18B20
  float bebeT = sensors.getTempCByIndex(0);  // Temperatura del bebé
  Serial.println(bebeT);

  // Simular la temperatura axilar del bebé
  float axillaryTemp = bebeT;

  // Convertir valores a cadena para mostrar en HTML
  char charValBebeT[10], charValH[10], charValT[10];
  dtostrf(T, 4, 2, charValT);
  dtostrf(H, 4, 0, charValH);
  dtostrf(bebeT, 4, 2, charValBebeT);

  // Mostrar los datos en la pantalla LCD
  lcd.setCursor(0, 0);
  lcd.print("T: ");
  lcd.print(T);
  lcd.print(" C ");
  lcd.print(": ");
  lcd.print(H);
  lcd.print(" %");

  lcd.setCursor(0, 1);
  lcd.print("T Baby: ");
  lcd.print(bebeT);
  lcd.print(" C");

  // Verificar si la temperatura del bebé está en rango seguro
  bool isTempAxillarySafe = (axillaryTemp >= 36.5 && axillaryTemp <= 37.5);

  // Verificar si se cumplen las condiciones del incubador
  bool conditionsMet = (T >= axillaryTemp + 1.5) && (H >= 70 && H <= 100) && isTempAxillarySafe;

  // Controlar el relé según las condiciones
  if (conditionsMet && !lastRelayState) {
    turnOnHumidifier();    // Encender el humidificador
    lastRelayState = true; // Actualizar estado
  } else if (!conditionsMet && lastRelayState) {
    turnOffHumidifier();   // Apagar el humidificador
    lastRelayState = false; // Actualizar estado
  }

  // Manejar solicitudes HTTP
  WiFiClient client = server.available(); // Escuchar nuevos clientes

  if (client) { // Si hay un cliente conectado
    currentTime = millis();
    previousTime = currentTime;
    Serial.println("New Client."); 
    String currentLine = ""; 
    while (client.connected() && currentTime - previousTime <= timeoutTime) {
      currentTime = millis();
      if (client.available()) {
        char c = client.read(); 
        Serial.write(c); 
        header += c;

        if (c == '\n') {  // Si se recibe un salto de línea (fin de solicitud)
          if (currentLine.length() == 0) { // Solicitud HTTP completa

            // Enviar respuesta HTTP
            client.println("HTTP/1.1 200 OK");
            client.println("Content-type:text/html");
            client.println("Connection: close");
            client.println();

            // Control del GPIO 27 desde la web
            if (header.indexOf("GET /27/on") >= 0) {
              Serial.println("GPIO 27 ON");
              output27State = "ON";
              turnOnHumidifier();     // Enciende el humidificador
              lastRelayState = true;  // Actualiza el estado
            } else if (header.indexOf("GET /27/off") >= 0) {
              Serial.println("GPIO 27 OFF");
              output27State = "OFF";
              turnOffHumidifier();    // Apaga el humidificador
              lastRelayState = false; // Actualiza el estado
            }

            // Generar página web dinámica con datos
            client.println("<!DOCTYPE html><html>");
            client.println("<head><meta http-equiv='refresh' content='3' name=\"viewport\" content=\"width=device-width, initial-scale=1\">");
            client.println("<link rel=\"icon\" href=\"data:,\">");
            client.println("<style>html { font-family: Helvetica; display: inline-block; margin: 0px auto; text-align: center;}");
            client.println(".button { background-color: #4CAF50; border: none; color: white; padding: 16px 40px; width: 30%}");
            client.println(".ok { background-color: #4CAF50; border: none; color: white; padding: 16px 40px; width: 35%; display: block; margin-left: auto; margin-right: auto;}");
            client.println(".bad { background-color: #8B0000; border: none; color: white; padding: 16px 40px; width: 35%; display: block; margin-left: auto; margin-right: auto;}");
            client.println("text-decoration: none; font-size: 30px; margin: 2px; cursor: pointer;}");
            client.println(".button2 {background-color: #8B0000;}</style></head>");
            client.println("<body><h1>INCUBATOR #01</h1>");

            // Mostrar temperatura del incubador
            client.println("<p>GPIO 4 - Incubator temperature </p>"); 
            if (T > bebeT + 1.5) {
              client.println("<p class=\"ok\">" + String(charValT) + "</p>");
            } else {
              client.println("<p class=\"bad\">" + String(charValT) + "</p>");
            }

            // Mostrar humedad del incubador
            client.println("<p>GPIO 4 - Incubator humidity </p>");
            if (H > 70) {
              client.println("<p class=\"ok\">" + String(charValH) + "</p>");
            }


6.2 Esquemáticos
Diagrama de conexión de los sensores: Incluye las conexiones del sensor DHT11, Dallas y el relé con el ESP32.
Diagrama del circuito del humidificador: Mostrando la conexión al relé y al ESP32.
