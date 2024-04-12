https://www.luisllamas.es/esp32-pwm/

### ## Cómo usar las salidas analógicas PWM en un ESP32
El ESP32 cuenta con múltiples pines que admiten la funcionalidad de PWM, lo que nos da una amplia flexibilidad para controlar diversos dispositivos.

Cada modelo de ESP32 tiene una cantidad de PWM disponibles saliendo. Por ejemplo, el ESP32 tiene 16, mientras que el ESP32-S3 tiene 8.

Sin embargo, el funcionamiento es algo distinto de lo que estamos acostumbrados en un Arduino “convencional”. Esto es debido a que el ESP32 dispone más de una forma de generar salidas PWM.

El equivalente al analogWrite que se emplea en Arduino para generar un PWM, en el caso del ESP32 sería la modulación que llaman ledc.

Aunque la función se llama ledc, no significa que únicamente sirva para LEDs. Puede usarse para cualquier dispositivo, incluidos motores, transitores, etc.