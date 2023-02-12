## Enunciado proyecto

La empresa SoftOne lo ha contratado para desarrollar una aplicación para gestionar información confidencial de una persona. Las personas requieren manejar información de ingreso (login) en sitios web o en aplicaciones, de sus tarjetas bancarias, de sus documentos de identificación e incluso de secretos personales. Esta aplicación va a llevar el nombre de Caja de Seguridad. Para iniciar el contrato, la empresa lo cita a una reunión para especificar sus necesidades, como se comenta a continuación.

Al iniciar la aplicación el usuario verá una pantalla en la que se le solicita una clave maestra para ingresar, si la clave maestra es correcta se le permite acceder a la pantalla principal. En la pantalla principal podrá ver el logo, la descripción de la aplicación Caja de Seguridad y el listado elementos que tienen guardados en la caja. El usuario verá, por cada elemento, el nombre del elemento, su tipo (login, tarjeta, identificación o secreto), las opciones de editar la información del elemento, borrar el elemento y ver clave asociada al elemento. En la pantalla principal, además del listado, el usuario podrá tener acceso a crear un elemento nuevo, a un listado de sus claves favoritas y a un reporte de seguridad del contenido de la caja.

Para crear un elemento nuevo el usuario podrá escoger primero el tipo de elemento que quiere crear y, de acuerdo al que escoja, podrá registrar la información requerida para el elemento. La información que se quiere guardar por tipo de elemento es la siguiente:

* Login: nombre del elemento, email asociado, el usuario, el password o clave, la url y una nota de texto
* Secreto: el nombre del elemento, el secreto, la clave y una nota de texto
* Identificación: el nombre del elemento, el número, el nombre completo, la fecha de nacimiento, la fecha de expedición, la fecha de vencimiento y una nota de texto
* Tarjeta: nombre del elemento, el número, el titular, la fecha de vencimiento, el código de seguridad (CVV), la clave, la dirección, el teléfono y una nota de texto.

Las claves que se usan en la aplicación se gestionan en la lista de claves favoritas. El usuario puede acceder a esta lista desde la pantalla principal. Para cada una de las claves, se muestra el nombre y se da la posibilidad de editar o de borrar la clave. Igualmente, el usuario puede crear una nueva clave desde esta pantalla y registrar el nombre de la clave, la clave y su confirmación y una pista. Si el usuario desea, puede solicitar que la aplicación genere automáticamente una clave segura.

Una clave se considera segura cuando cumple las siguientes características:

* Incluye números.
* Utiliza combinación de letras mayúsculas y minúsculas.
* Incluye uno de los siguientes caracteres especiales:
? - * ! @ # $ / () {} = . , ; :
* Tiene longitud mayor o igual a 8 caracteres.
* No tiene espacios en blanco.

El reporte de seguridad del contenido de la caja muestra para cada tipo de elemento cuántos elementos hay en la caja y los siguientes indicadores de seguridad

* La cantidad de claves inseguras: cantidad de claves de la lista de claves favoritas que NO cumplen las características de una clave segura.
* La cantidad de elementos próximos a vencer: elementos que tienen fecha de vencimiento a menos de 3 meses.
* La cantidad de claves usadas más de una vez.
* Nivel de seguridad: se calcula a través de la siguiente fórmula:

  Nivel de seguridad = SC * 0,5 + V * 0,2 + R * 0,3
  donde
  SC: es el porcentaje de claves que son seguras en la lista de claves favoritas.
  V: porcentaje de elementos que NO están por vencer (con respecto al total de elementos que tienen fecha de vencimiento).
  R: 0% si alguna clave se usa más de 3 veces, 50% si alguna clave se usa más de una vez, 100% si no hay claves que se usen más de una vez.