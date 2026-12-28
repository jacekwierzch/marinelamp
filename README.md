# Marine Lamp

## Test ESP32

1. Podlacz ESP32 do komputera przez USB. Nie podlaczaj jeszcze lampy ani
   zasilacza 36 V.
2. W Arduino IDE zainstaluj pakiet plytek **esp32 by Espressif Systems**.
3. Otworz `esp32_test/esp32_test.ino`, wybierz plytke
   **DOIT ESP32 DEVKIT V1** i port USB, a nastepnie wgraj program.
4. Otworz monitor portu szeregowego i ustaw predkosc **115200 baud**.
   Napis `ESP32 dziala` powinien pojawiac sie co sekunde.

Ten test sprawdza komunikacje z ESP32; nie steruje lampa ani LDD.
