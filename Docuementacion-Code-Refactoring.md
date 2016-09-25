El primer paso fue realizar el código del ejercicio que tiene por nombre cube_summation El paso numero dos es adecuar el cogido en el framework Laravel basado en un modelo vista controlador, se creo una clase controlador que tiene por nombre CubeSummationController.php, que se comunica a través del Routes para la interfaces de usuario (Vistas) se emplearon plades en formato webHtml que envía los parámetros vía post

El archivo file_input.php se encarga de interactuar con el usuario, el Route Direecciona a el controlador que finalmente ejecuta el código pasando los parámetros a la vista view("file_output".php);

Se tienen prueba unitaria cubeTest.php OK (1 test, 3 assertions).





1. Las variables no deben ser validadas con null para ello se debe emplear las funciones para determinar si han sido definidas tal como isset()y la funcion  is_null para comprobar que una variable es NULL 