# How to compile project using Github Action and change the pinout or enable multi-segments for your board.  

To use latest version of HyperSerialPico, you need latest HyperHDR v20 or newer and to use Github Action to build a custom firmware follow the steps in the order.

## If you do not follow the correct order given in the manual, the Github Action may not trigger after saving changes to the configuration file.

1) Fork the project. You will commit all changes to your forked repository.

![obraz](https://github.com/awawa-dev/HyperSerialPico/assets/69086569/bbba24f9-6abf-4f58-ac3d-e3d220358b3c)

---

2) Enable Github Action for your fork

![obraz](https://github.com/awawa-dev/HyperSerialPico/assets/69086569/f8946b00-5248-44bd-9015-0176a8afd070)

---

3) Make your changes to `CMakeLists.txt` file

![obraz](https://github.com/awawa-dev/HyperSerialPico/assets/69086569/11b6ad5c-bea9-42b1-9cf3-a6fff389988b)

---

4) Turn on the online editor

![obraz](https://user-images.githubusercontent.com/69086569/205494939-b65d830d-d98f-4439-b935-8a81732bfe0b.png)

---

5) Change default speed (`-DSERIALCOM_SPEED=`**2000000**) to desired speed.

---

6) Change pinout (`-DDATA_PIN=`**2** `-DCLOCK_PIN=`**4**) to desired pinout. `-DCLOCK_PIN` is used only for SPI leds, not for sk6812 or ws2812b.

---

7) Save changes (at the bottom of the page)

![obraz](https://user-images.githubusercontent.com/69086569/205495228-c1ca6647-16d4-4dea-a309-47a96b96a738.png)

---

8) After few minutes download your firmware

![obraz](https://user-images.githubusercontent.com/69086569/205495539-bbcd9219-8791-4759-9405-6ff4a99a9c26.png)

---

![205495660-214ca594-e1a4-4cbf-89d0-a5784a04c94c](https://user-images.githubusercontent.com/69086569/226194687-5fd892df-681d-4ff2-867e-8d6464c5ae6d.png)




