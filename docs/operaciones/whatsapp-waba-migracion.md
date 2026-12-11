# Migración de WhatsApp: Twilio a Meta Cloud API

Última actualización: 2026-08-14

## Objetivo

Migrar el número productivo de WhatsApp desde un WABA operado directamente con
Meta Cloud API, pero que conserva una línea de crédito heredada de Twilio, hacia
un WABA limpio con facturación directa de Meta.

La bandeja operativa actual es ChatFlow. La migración debe conservar esa bandeja
y actualizar los activos de Meta asociados al mismo registro. No se debe asumir
un cambio de proveedor: primero hay que confirmar el valor real de `provider` en
la integración existente.

## Activos de destino

| Activo | Identificador | Estado |
| --- | --- | --- |
| App de Meta | `Swip WABA API` | Creada |
| App ID | `1784280369556222` | Activo |
| Portafolio comercial | `727540545539118` | `swip.mx` |
| Usuario del sistema | `61593215166567` | `Swip WABA API`, acceso de empleado |
| WABA de prueba | `651592664007394` | Cuenta de prueba creada por Meta for Developers; no usar como destino productivo |
| Número de prueba de Meta | `+1 555 629 8033` | Solo pruebas; no es el número productivo |
| Phone Number ID de prueba | `718192068040444` | Asociado únicamente al número de prueba |

## Activos de origen

| Activo | Identificador | Estado |
| --- | --- | --- |
| Operación actual | Meta Cloud API directa | El número no es operado por Twilio |
| WABA anterior | `1260814982106636` | Origen; conserva una línea de crédito heredada de Twilio |
| Número productivo | `+52 1 55 2056 8892` | No eliminar; se transferirá al WABA nuevo |
| Phone Number ID de origen | `757210707475221` | ID actual en el WABA de Twilio; puede cambiar al migrar |
| Nombre visible | `swip` | Aprobado |
| Phone Number ID de destino | Pendiente | Confirmar inmediatamente después de la migración |

## WABAs productivos encontrados en el portafolio

| Nombre mostrado | WABA ID | Clasificación |
| --- | --- | --- |
| `swip` | `2097876861134006` | Destino confirmado; vacío, sin Twilio y con facturación directa de Meta |
| `swip` | `1260814982106636` | Origen confirmado; Cloud API directa con línea de crédito heredada de Twilio |

No seleccionar un WABA únicamente por su nombre. Se debe confirmar qué números
contiene y cuál tiene asociada la línea de crédito de Twilio.

## Estado de la migración

- [x] Crear la app `Swip WABA API`.
- [x] Agregar el caso de uso de WhatsApp.
- [x] Crear la cuenta de prueba automática de Meta for Developers.
- [x] Seleccionar como destino el WABA productivo vacío y limpio
      `2097876861134006`; no es necesario crear otro.
- [x] Confirmar que el WABA destino pertenece al portafolio comercial correcto.
- [x] Registrar un método de pago directo de Meta en el WABA destino.
- [ ] Registrar WABA ID, Phone Number ID y número productivo de origen.
- [x] Desactivar temporalmente la verificación en dos pasos del número en el
      WABA de Twilio.
- [ ] Completar la migración del número productivo. Estado: el número ya aparece
      en el WABA destino y el nombre `swip` está aprobado, pero figura como
      `No verificado`; falta completar OTP/registro. La línea móvil fue dada de
      baja por Movistar y se requiere recuperar/reactivar el mismo número para
      recibir el código por SMS o llamada.
- [ ] Confirmar que el número figure como conectado en el WABA nuevo y como
      transferido en el anterior.
- [x] Crear el usuario del sistema y asignarle la app y el WABA destino.
- [x] Generar y almacenar de forma segura el token permanente.
- [ ] Configurar y validar webhooks.
- [ ] Adaptar el proyecto ChatFlow para recibir webhooks de Meta Cloud API y
      enviar mensajes con el token del usuario del sistema.
- [ ] Reactivar la verificación en dos pasos.
- [ ] Probar mensajes entrantes, salientes y estados de entrega.

## Reglas de seguridad

- No registrar App Secret, tokens de acceso, PIN de verificación en dos pasos ni
  códigos recibidos por SMS o llamada en este documento.
- No eliminar el número del WABA de Twilio antes de iniciar la transferencia
  oficial.
- La línea de crédito puede permanecer en el WABA anterior; el WABA nuevo debe
  utilizar facturación directa de Meta.
- El número y el Phone Number ID de prueba no deben utilizarse en producción.
- El WABA `651592664007394` es una cuenta de prueba y no debe recibir el número
  productivo durante la migración.
