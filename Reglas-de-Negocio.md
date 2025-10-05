[Inicio](Home) | [Modelo conceptual grupal](Modelo-conceptual-grupal) | [Modelos individuales](Modelos-conceptuales-individuales) | [Distribución de Entidades](Distribución-de-Entidades) | [Reglas de Negocio](Reglas-de-Negocio)

# Tabla pde reglas de negocio

En la siguiente tabla se describen las reglas de negocio 

| Entidad/Asociación                         | Método | Regla | Responsable |
|----------------------------------|----------------------------------|---|---|
| Person, Administrator, User | Leonardo Alejandro Guio Moreno   | | |
| Notification , Product, Service | Andrés Felipe Correa Méndez      | | |
| Branch, Reservation, Review | Brayan Steven Sánchez Casilima   | | |

ShoppingCart | Create | No se puede crear un carrito sin usuario asociado | Alexander Morales Ujueta
ShoppingCart | Update | No se puede agregar productos inexistentes al carrito | Alexander Morales Ujueta
ShoppingCart | Delete | No se puede eliminar un carrito si tiene una orden activa | Alexander Morales Ujueta
Multimedia | Create | No se puede asociar multimedia sin entidad válida (producto/servicio/sucursal) | Alexander Morales Ujueta
Multimedia | Update | No se puede actualizar multimedia con archivo corrupto o formato no soportado | Alexander Morales Ujueta
Multimedia | Delete | No se puede eliminar multimedia si es principal en la entidad | Alexander Morales Ujueta
Payment | Create | No se puede crear un pago sin método de pago válido | Alexander Morales Ujueta
Payment | Update | No se puede actualizar el pago si ya fue procesado | Alexander Morales Ujueta
Payment | Delete | No se puede eliminar un pago asociado a una orden completada | Alexander Morales Ujueta
