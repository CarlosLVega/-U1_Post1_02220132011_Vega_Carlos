
## Identificación de Violaciones SOLID

 ## 1. Violación del Principio de Responsabilidad Única (SRP)

La clase OrderManager tiene múltiples responsabilidades:

- Cálculo de descuentos

- Persistencia en archivo

- Envío de notificaciones

- Cálculo de impuestos

- Generación de reportes

Tiene múltiples razones de cambio, lo que viola SRP.

## 2. Violación del Principio Abierto/Cerrado (OCP)

La lógica de descuentos está implementada con condicionales dentro del método createOrder().

Si se requiere agregar nuevos tipos de descuento (VIP, promociones, cupones), es necesario modificar el código existente, en lugar de extenderlo.

Esto viola OCP.

## 3. Violación del Principio de Inversión de Dependencias (DIP)

La clase depende directamente de implementaciones concretas:

- FileWriter para persistencia

- System.out.println para notificaciones

El módulo de alto nivel depende de detalles de bajo nivel en lugar de depender de abstracciones.

Esto viola DIP.

## 4. Problema de Encapsulamiento (Diseño débil del modelo)

Los pedidos se almacenan como List<String[]>, utilizando índices mágicos (o[0], o[1], etc.).

Esto genera:

- Bajo tipado

- Código frágil

- Alto riesgo de errores

No existe una clase Order que modele correctamente la entidad.


