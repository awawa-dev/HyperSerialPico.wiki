# How to compile project using Github Action and change the pinout or enable multi-segments for your board.  

To use latest version of HyperSerialPico, you need latest HyperHDR v20 or newer and to use Github Action to build a custom firmware follow the steps in the order.

## If you do not follow the correct order given in the manual, the Github Action may not trigger after saving changes to the configuration file. Then you need to re-save/commit some new changes to trigger the build process if the Github action was finally enabled.

1) Fork the project. You will commit all changes to your forked repository.

![obraz](https://github.com/awawa-dev/HyperSerialPico/assets/69086569/bbba24f9-6abf-4f58-ac3d-e3d220358b3c)

---

2) Enable Github Action for your fork

![obraz](https://github.com/awawa-dev/HyperSerialPico/assets/69086569/f8946b00-5248-44bd-9015-0176a8afd070)

---

3) Make your changes to `CMakeLists.txt` file

![obraz](https://github.com/awawa-dev/HyperSerialPico/assets/69086569/11b6ad5c-bea9-42b1-9cf3-a6fff389988b)

---

4) Turn on the online editor and change the settings you need

![obraz](https://github.com/awawa-dev/HyperSerialPico/assets/69086569/ce1bae48-5ce2-4219-8be7-1dc8163ae85a)

---

5) When you're ready, save/commit your changes

![obraz](https://github.com/awawa-dev/HyperSerialPico/assets/69086569/66acbcaf-a821-4d43-bae0-5b581c5bf3d2)

---

6) The firmware build should start immediately. After few minutes download your firmware

![obraz](https://github.com/awawa-dev/HyperSerialPico/assets/69086569/44da3244-e896-4fd9-871c-224559653355)

---

![205495660-214ca594-e1a4-4cbf-89d0-a5784a04c94c](https://user-images.githubusercontent.com/69086569/226194687-5fd892df-681d-4ff2-867e-8d6464c5ae6d.png)




