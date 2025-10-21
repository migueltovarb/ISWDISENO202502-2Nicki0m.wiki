# Escenarios de Calidad para Plataforma de Pedidos para un Restaurante
## EC001 Respuesta rápida en la navegación

**Atributo de calidad:** Rendimiento

**Descripción**
El sistema debe responder de forma fluida al momento de navegar por el menú y agregar productos al carrito.

**Escenario**

* Fuente del estímulo: Cliente
* Estímulo: Explora las categorías del menú y selecciona productos.
* Entorno: Con varios usuarios conectados al mismo tiempo.
* Artefacto afectado: Interfaz web y conexión con la base de datos.
* Respuesta esperada: El sistema carga los productos sin trabarse ni mostrar errores.
* Criterio de evaluación: Cada acción (clic o carga de productos) debe responder en menos de 3 segundos.

## EC002 Protección de los datos de pago
**Atributo de calidad:** Seguridad

**Descripción**
El sistema debe proteger la información sensible cuando el cliente realiza un pago con tarjeta.

**Escenario**

* Fuente del estímulo: Cliente
* Estímulo: Realiza el pago con tarjeta desde el formulario del pedido.
* Entorno: Durante la confirmación de compra.
* Artefacto afectado: Módulo de pago.
* Respuesta esperada: Los datos se envían por una pasarela segura y no se almacenan en la base de datos del sistema.
* Criterio de evaluación: Ninguna información de tarjeta queda guardada localmente.

## EC003 Continuidad del servicio
**Atributo de calidad:** Disponibilidad

**Descripción**
El sistema debe seguir funcionando aunque haya un fallo temporal en la conexión o el servidor.

**Escenario**

* Fuente del estímulo: Cliente
* Estímulo: Intenta hacer un pedido cuando la conexión a internet se interrumpe momentáneamente.
* Entorno: Durante el uso normal del sistema.
* Artefacto afectado: Backend del sistema.
* Respuesta esperada: El sistema muestra un mensaje de error claro y permite reintentar el pedido sin perder los datos del carrito.
* Criterio de evaluación: El usuario puede recuperar su pedido después de reconectarse.

## EC004 Facilidad de uso
**Atributo de calidad:** Usabilidad

**Descripción**
El sistema debe ser fácil de entender para que cualquier cliente pueda realizar un pedido sin ayuda.

Escenario

* Fuente del estímulo: Cliente nuevo.
* Estímulo: Entra al sistema y realiza un pedido por primera vez.
* Entorno: Desde un navegador web o dispositivo móvil.
* Artefacto afectado: Interfaz de usuario.
* Respuesta esperada: Puede navegar, agregar productos y confirmar el pedido sin confusión.
* Criterio de evaluación: Completa su pedido en menos de 5 pasos.

## EC005 Facilidad de actualización
**Atributo de calidad:** Mantenibilidad

**Descripción**
El sistema debe permitir actualizar el menú o corregir errores sin afectar los pedidos activos.

**Escenario**

* Fuente del estímulo: Administrador del restaurante.
* Estímulo: Modifica un producto del menú mientras hay pedidos en curso.
* Entorno: En funcionamiento normal del sistema.
* Artefacto afectado: Módulo de administración.
* Respuesta esperada: Los cambios en el menú se guardan correctamente sin interrumpir pedidos ya iniciados.
* Criterio de evaluación: Ningún pedido activo se cancela ni se pierde información.