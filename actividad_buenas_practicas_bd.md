#### Alvaro Vasquez
# Parte 1
### Analice los siguientes nombres:  
- tabla1 · datosx · clientes2026 · user1 · prueba · indice1  
### Propuestas:
- tbl_1 · dto_x · tbl_cliente · user_1 · test · idx_1  
- El nuevo nombre es mejor porque no solo es una simplificacion de la palabra tabla, si no que tambien es un formato que permite visualizar el resto de tablas, tal cual como idx, dto.
# Parte 2
### Preguntas 
- ¿Cada cuánto realizaría un respaldo?
- R: Los respaldos deberian hacerse por ejemplo una vez a la semana.
- ¿Dónde almacenaría los respaldos?
- R: Los respaldos deberian almacenarse en servidores separados, para evitar problemas en las dos copias de los datos a la vez. 
- ¿Cómo identificaría cada archivo?
- R: Cada archivo Los reconoceria por la fecha y hora correspondiente del respaldo en que momento se hizo y tambien una bitacora de como se hizo en caso que se haya hecho manualmente.
- ¿Por qué sería importante probar periódicamente la restauración?
- R: Porque puede por alguna razon que deje de funconar y es mejor estar praparado para cualquier, problema en la base de datos de respaldo.
# Parte 3


| Campo | Información |
| :--- | :--- |
| Fecha y hora | 17/08/2026 14:24 |
| Responsable | user_ventas |
| Cambio realizado | Consulta de informacion tabla tbl_ventas |
| Script/comando utilizado | `CREATE USER user_ventas IDENTIFIED BY "123";`<br>`GRANT CREATE SESSION TO user_ventas;`<br>`GRANT SELECT ON ventas TO user_ventas;` |
| Motivo del cambio | Solicitud de informacion de las ventas historicas |


# Parte 4

## Un desarrollador informa:
“Necesito modificar una tabla de producción ahora mismo. Es un cambio pequeño, así que no
creo que sea necesario hacer respaldo ni registrarlo.”

### Responda:
- ¿Autorizaría el procedimiento?
- No autorizaria el procedimiento.
- ¿Qué debería realizar antes del cambio?
- Deberia asegurarse de tener un backup o un Respaldo antes de hacer el cambio en caso de cualquier problema.
- ¿Qué debería registrar después?
- Deberia hacer una bitacora con el formato establecido.

### Justificacion 

- Antes de cualquier modificacion o cualquier transaccion en la base de datos se debe verificar que haya un respaldo de la base de datos, para en caso de cualquier problema con la consulta o la perdida de algunos datos poder recuperar todo, tambien no menor se debe hacer un registro con una bitacora de como o que modificcion se hizo incluyendo la fecha, hora y el script correspondiente junto con el nombre del responsable.