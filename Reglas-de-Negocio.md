[Inicio](Home) | [Modelo conceptual grupal](Modelo-conceptual-grupal) | [Modelos individuales](Modelos-conceptuales-individuales) | [Distribución de Entidades](Distribución-de-Entidades) | [Reglas de Negocio](Reglas-de-Negocio) | [Explicacion Frontend](Video-De-Explicación-Del-Frontend)

# Tabla pde reglas de negocio

En la siguiente tabla se describen las reglas de negocio 

| Entidad/Asociación                         | Método | Regla | Responsable |
|----------------------------------|----------------------------------|---|---|
| Person | Create | No se puede registrar una persona sin nombre, apellido, correo electrónico y contraseña | Leonardo Alejandro Guio Moreno |
| Person | Create | El correo electrónico debe tener un formato válido y no puede repetirse en otra persona registrada | Leonardo Alejandro Guio Moreno |
| Person | Uptade | No se puede modificar el correo electrónico si está asociado a un usuario activo | Leonardo Alejandro Guio Moreno |
| Person | Delete | No se puede eliminar una persona si está vinculada a un usuario o un administrador activo | Leonardo Alejandro Guio Moreno |
| User | Create | No se puede crear un usuario si no existe previamente una persona con datos válidos | Leonardo Alejandro Guio Moreno |
| User | Uptade | Un usuario no puede cambiar su correo electrónico a uno ya registrado | Leonardo Alejandro Guio Moreno |
| User | Delete | No se puede eliminar un usuario que tenga reservas o pedidos activos | Leonardo Alejandro Guio Moreno |
| Admin | Create | Solo un administrador existente puede crear otro administrador a partir de una persona registrada | Leonardo Alejandro Guio Moreno |
| Admin | Delete | No se puede eliminar un administrador si es el único activo en el sistema | Leonardo Alejandro Guio Moreno |
|Notification | Create | Enviar alerta interna si falla la reserva de stock o el cobro | Andres Felipe Correa|
|Service | Create | price ≥ 0 | Andres Felipe Correa|
|Service | Update | No se puede desactivar un servicio con citas/órdenes programadas | Andres Felipe Correa|
|Service | Delete | Solo se permite borrado lógico si existe historial | Andres Felipe Correa|
|Product | Create | price ≥ 0 y con máximo 2 decimales | Andres Felipe Correa|
|Product | Update | No se puede reducir stock por debajo del total de reservas en órdenes abiertas | Andres Felipe Correa|
|Product | Delete | Prohibido eliminar si hay OrderDetails asociados | Andres Felipe Correa|
|Order | Create | El cliente debe existir y estar activo | Andres Felipe Correa|
|Order | Update | Transiciones de estado válidas | Andres Felipe Correa|
|Order | Update | Al pasar a CONFIRMED, verificar stock suficiente para cada Product y reservar cantidades | Andres Felipe Correa|
|Order | Update | Al pasar a PAID, descontar stock reservado de Products | Andres Felipe Correa|
|Order | Update | No se permite editar cliente, moneda, ítems o precios cuando la orden está PAID o CANCELLED | Andres Felipe Correa|
|Order | Delete | No se puede eliminar una orden PAID; solo anulación vía CANCELLED | Andres Felipe Correa|
|OrderDetail | Create | quantity debe ser entero > 0 | Andres Felipe Correa|
|OrderDetail | Update | No se puede cambiar price si la orden está CONFIRMED o superior | Andres Felipe Correa|
|OrderDetail | Delete | No se puede eliminar ítems si la orden está PAID o CANCELLED. | Andres Felipe Correa|
| Branch, Reservation, Review | Brayan Steven Sánchez Casilima   | | |
|ShoppingCart | Create | No se puede crear un carrito sin usuario asociado | Alexander Morales Ujueta|
|ShoppingCart | Update | No se puede agregar productos inexistentes al carrito | Alexander Morales Ujueta|
|ShoppingCart | Delete | No se puede eliminar un carrito si tiene una orden activa | Alexander Morales Ujueta|
|Multimedia | Create | No se puede asociar multimedia sin entidad válida | Alexander Morales Ujueta|
|Multimedia | Update | No se puede actualizar multimedia con archivo corrupto o no soportado | Alexander Morales Ujueta|
|Multimedia | Delete | No se puede eliminar multimedia si es principal en la entidad | Alexander Morales Ujueta|
|Payment | Create | No se puede crear un pago sin método de pago válido | Alexander Morales Ujueta|
|Payment | Update | No se puede actualizar el pago si ya fue procesado | Alexander Morales Ujueta|
|Payment | Delete | No se puede eliminar un pago asociado a una orden completada | Alexander Morales Ujueta|

