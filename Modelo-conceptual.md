## Modelo conceptual consolidado

## Modelo conceptual

![class-diagram](https://user-images.githubusercontent.com/124641792/218328066-fda21d53-1aa6-41a1-b9a7-f7fa5ee6b0d6.png)

| Concepto | Descripción       | Observaciones      |
|----------|-------------------|--------------------|
| Caja de seguridad | Es la entidad que se encarga de almacenar y gestionar elementos de seguridad  | Es la clase que principal, sin esta no pueden existir las otras |
| Elemento de seguridad | Son los elementos o piezas importantes para guardar en la aplicación | Hay cuatro tipos de estos elementos |
| Login | Es un subtipo de elemento de seguridad que permite almacenar información del login de diferentes aplicaciones web | Este elemento contiene clave |
| Secreto| Es un subtipo de elemento de seguridad que permite guardar secretos o cosas relevantes | Este elemento contiene clave |
| Tarjeta| Permite guardar la información de la tarjeta de crédito o débito | Este elemento contiene clave |
| Identificación| Es un subtipo de elemento de seguridad permite almacenar información personal de identificación | Este elemento NO contiene clave |
| Clave (clave favorita)| Permite guardar passwords o claves de acceso a los diferentes elementos de seguridad que utilicen esta clase| |
| CajaDeSeguridad_ElementoDeSeguridad| Una caja de seguridad puede tener varios elementos de seguridad | relación de agregación |
| ElementoDeSeguridad_Login | Demuestra la relación de herencia entre la clase login y la del elemento de seguridad | relación de herencia |
| ElementoDeSeguridad_Secreto | Demuestra la relación de herencia entre la clase secreto y la del elemento de seguridad| relación de herencia |
| ElementoDeSeguridad_Tarjeta | Demuestra la relación de herencia entre la clase tarjeta y la del elemento de seguridad| relación de herencia |
| ElementoDeSeguridad_Identificacion | Demuestra la relación de herencia entre la clase Identificación y la del elemento de seguridad| relación de herencia |
| Login_Clave | Cada Login consiste de una clave y esta puede ser usada en varios Login| relación de agregación |
| Secreto_Clave | Cada Secreto consiste de una clave y esta puede ser usada en varios Secretos| relación de agregación |
| Tarjeta_Clave | Cada Tarjeta consiste de una clave y esta puede ser usada en varios Tarjetas| relación de agregación |

