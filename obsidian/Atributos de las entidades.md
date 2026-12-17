[[Entidades en el sistema de bufete|Lista de entidades]]


todas las entidades tendran como atributo:
- creado
- creado_por
- modificado
- modificado_por
- puede_existir

Persona
- **primer_nombre**
- segundo_nombre
- **primer_apellido**
- segundo_apellido
- rut
- direccion_domicilio
- correo
- telefono
- nacionalidad
Cliente
- **id_persona**
- whatsapp
- fecha_nacimiento
- estado_civil
- oficio
- preferencia_contacto
Contraparte
- **id_persona**
- representante_legal
- rol (demandado, demandante, denunciado, querellado, deudor, acreedor, empleador, trabajador,)
Empleado
- **id_persona**
- estado_civil (Soltero/a, Casado/a, Conviviente civil, Divorciado/a, Viudo/a, Separado/a judicialmente)
- estado (activo, suspendido, desvinculado)

Captacion
- **id_cliente**
- **id_empleado**
- canal_primer_contacto
- hora
- estado (nuevo, contactado, cita agendada, propuesta enviada, convertido en cliente, descartado/no contratado)

Cita
- **id_cliente**
- **id_empleado** (que agendo la cita)
- hora
- fecha
- asunto
- area_juridica (Civil, penal, laboral, familia, comercial, corporativo, tributario, administrativo, constitucional, procesal, consumidor, inmobiliario, migratorio, ambiental, minero, aguas, propiedad intelectual, propiedad industrial, seguridad social, cobranza laboral y previsional, policía local, aduanero, marítimo, aeronáutico, bancario y financiero, competencia, salud, digital y datos personales, internacional público, internacional privado)

Rol
- nombre

Usuario
- **id_rol**
- **id_empleado**
- clave

Caso
- **id_cita**
- **id_empleado** (que atendio al cliente)
- estado (aplica, fuera de alcanse, inviable, sin presupueso)

Servicio
- nombre
- descripcion

Cuota de Honorario
- cantidad
- fecha_vencimiento
- pagada (true/false)

Contrato
- **id_caso**
- **id_empleado** (que atendio al cliente)
- fecha_vencimiento
- estado (borrador, enviado, negociación, vigente, suspendido, finalizado, rescindido, rechazado, vencido, anulado)

Cuotas por servicio
- **id_servicio**
- **id_cuota_honorario**

Servicios por contrato
- **id_contrato**
- **id_servicio**

Expediente
- **id_contrato**
- id_empleado (abogado asignado)

Movimiento
- **id_expediente**
- descripcion

Archivo
- nombre
- descripcion
- tipo (png, jpge, docx, pdf, mp3, mp4)
- link

Tarea
- nombre
- fecha_vencimiento
- prioridad (baja, media, alta)

Notificacion
- titulo
- descripcion