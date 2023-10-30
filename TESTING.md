### Actividad  Testing automatizado Selenium IDE - Swags Labs (Archivo SIDE)
https://drive.google.com/file/d/1X8b1d2Xx2Y-TV34wON-sO6Uitm7fGWEZ/view?usp=sharing

## Presentacion en Video. - Testing automatizado con selenium IDE - Swags Labs:
https://drive.google.com/file/d/1luH_vwRU0CXoKhnh4Ef7DGNzYolCvKa2/view?usp=sharing

## Casos de prueba Swags Labs

| ID  | Objetivo  | Prioridad  | Trazabilidad  | Precondiciones  | Entradas  | Resultados Esperados  | Resultados Reales  |
|---- |------------ |------------ |-------------- |------------------- |----------- |---------------------- |-------------------- |
| CP1  | Ingresar a https://www.saucedemo.com/ sin datos de entrada  | 1  | Ingresar a https://www.saucedemo.com/, presionar Login  | Sitio de prueba https://www.saucedemo.com/ accesible  | Nombre de Usuario y Contraseña sin valor  | Visualizar un mensaje que detalle que los campos deben tener valor  | Se visualiza el siguiente mensaje: Se requiere nombre de usuario  |
| CP2  | Ingresar a https://www.saucedemo.com/ sólo con usuario  | 2  | Ingresar a https://www.saucedemo.com/, ingresar sólo Nombre de Usuario, presionar Login  | Sitio de prueba https://www.saucedemo.com/ accesible  | Nombre de Usuario con valor y Contraseña sin valor  | Visualizar un mensaje que detalle que el campo Contraseña tiene que tener un valor  | Se visualiza el siguiente mensaje: se requiere contraseña  |
| CP3  | Ingresar a https://www.saucedemo.com/ sólo con contraseña  | 3  | Ingresar a https://www.saucedemo.com/, ingresar sólo el campo Usuario, presionar Login  | Sitio de prueba https://www.saucedemo.com/ accesible  | Nombre de Usuario sin valor y Contraseña con valor  | Visualizar un mensaje que detalle que el campo Nombre de Usuario tiene que tener un valor  | Se visualiza el siguiente mensaje: se requiere nombre de usuario  |
| CP4  | Ingresar a https://www.saucedemo.com/ con usuario y contraseña no válidos  | 4  | Ingresar a https://www.saucedemo.com/, ingresar Nombre de Usuario y contraseña aleatorio, presionar Login  | Sitio de prueba https://www.saucedemo.com/ accesible  | Nombre de Usuario con valor y Contraseña con valor aleatorio o los siguientes datos: Nombre: prueba_testing Contraseña: prueba1234 | Visualizar un mensaje que detalle que no corresponde a un usuario registrado  | Se visualiza el siguiente mensaje: El nombre de usuario y la contraseña no coinciden con ningún usuario en este servicio  |
| CP5  | Ingresar a https://www.saucedemo.com/ con usuario y contraseña válido  | 5  | Ingresar a https://www.saucedemo.com/, ingresar Nombre de Usuario y contraseña válidos, presionar Login  | Sitio de prueba https://www.saucedemo.com/ accesible, contar con usuario y contraseña válido  | Nombre de Usuario "standard_user" y contraseña "secret_sauce  | Visualizar la página https://www.saucedemo.com/inventory.html  | Se visualiza el contenido de la página https://www.saucedemo.com/inventory.html  |
