# SensorAproximacao
## Sobre o sensor:
![IMG_20250827_143309941](https://github.com/user-attachments/assets/6cae1e05-6528-43aa-a428-8c1005d5c4ed)
Vcc foi conectado com 5V
Trif foi conectado na porta 8 
Echo foi conectado com o 18
GND conectado com GND

## Código:
#include <EasyUltrasonic.h>
// Se a distancia for entre 2 e 10, vermelho, se for + que 11, verde
EasyUltrasonic sensor;


float distancia = 0;






void setup() {
Serial.begin(9600);
sensor.attach(18, 4, 2, 400);
}


void loop() {
distancia = sensor.getDistanceCM();
Serial.print(distancia);
Serial.println(" CM");


delay(1000);


}
