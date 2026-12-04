# HIDEFIT — Sistema comercial e inventario (Lab. Bases de Datos II · Unicauca)

Aplicación **Spring Boot (Java 17) + Thymeleaf** sobre **Oracle 18c+**.
Regla de arquitectura: **Java no tiene ni una sentencia SQL**. Toda consulta, regla
de negocio y transacción vive en Oracle (paquetes, funciones, triggers) y Java solo
las invoca con `CallableStatement` desde una única clase: `datos/OracleGateway.java`.

Integrantes: Britney Benitez Ordoñez · David Santiago Bolaños Lopez ·
Carlos Andres Caicedo Daza · Sara Lucia Herrera Alvarez.

---

## 1. Instalación (cada integrante en su computador)

| Paso | Archivo | Como | Nota |
|---|---|---|---|
| 0 | `database/00_CREAR_USUARIO.sql` | SYSTEM en XEPDB1 | Solo si el usuario HIDEFIT no existe |
| 1 | `database/01_DDL.sql` | HIDEFIT, F5 | **Destructivo**: borra y crea tablas |
| 2 | `database/02_DATOS.sql` | HIDEFIT, F5 | Datos demo. Solo una vez |
| 3 | `database/03_COMPLEMENTO_ENTREGA_FINAL.sql` | HIDEFIT, F5 | **No destructivo**. Si ya tienen la BD, ejecuten SOLO este |
| 4 | `database/04_PRUEBAS_COMPLEMENTO.sql` | HIDEFIT, F5 | Evidencias (pantallazos) |

Al final del paso 3 deben salir 7 objetos `VALID` y la consulta de `USER_ERRORS` vacía.

Arrancar la app:

```bash
# Ajusten la clave del usuario HIDEFIT (o editen application.properties)
export DB_PASSWORD=su_clave            # Windows PowerShell: $env:DB_PASSWORD="su_clave"
# export DB_URL=jdbc:oracle:thin:@//localhost:1521/XEPDB1   (valor por defecto)
mvn spring-boot:run
```

Abrir http://localhost:8080 — usuarios demo (clave `Demo12345!`):
`admin@hidefit.test` (administrador), `luis@hidefit.test` (vendedor), `ana@hidefit.test` (cliente).

---

## 2. Requisitos de la profesora → dónde están

| Requisito | Britney (Catálogo) | David (Proveedores/Compras) | Carlos Andrés (Ventas/Pagos) | Sara (Usuarios/Inventario) |
|---|---|---|---|---|
| Trigger de regla de negocio | `TRG_VARIANTE_SKU` | `TRG_COMPRA_TRANSICION` | `TRG_VENTA_TRANSICION` | `TRG_MOVIMIENTO_STOCK` |
| Paquete CRUD | `PKG_PRODUCTO` | `PKG_PROVEEDOR` | `PKG_VENTA` | `PKG_USUARIO` |
| Función con cursor | `FN_STOCK_DISPONIBLE_PRODUCTO` | `FN_VALIDAR_COMPRA` | `FN_VALIDAR_STOCK_VENTA` | `FN_COMISION_VENDEDOR` |
| Regla con transacción | `TX_REGISTRAR_PRODUCTO_COMPLETO` | `TX_APROBAR_COMPRA` | `TX_APROBAR_PAGO` | `TX_REGISTRAR_EMPLEADO` |
| Proceso en la app | `/productos` (registrar completo) | `/compras` (crear → aprobar) | `/carrito` → `/pagos` (checkout y aprobación) | `/usuarios` (registrar empleado) |
| CRUD en la app | `/productos`, `/productos/{id}` | `/proveedores` | `/ventas` | `/usuarios` |

**2 reportes** (`/reportes`, paquete `PKG_APP_REPORTES`): productos más vendidos por
categoría y clientes con su comportamiento de compra. Los dos usan JOIN de 3–5 tablas,
`GROUP BY`, `WHERE` y `HAVING`, con filtros que el usuario cambia en pantalla.

Las 4 funciones con cursor se ven funcionando dentro de la app (no hay una página
técnica aparte; la explicación de PL/SQL la hace el equipo en la sustentación):
`FN_STOCK_DISPONIBLE_PRODUCTO` → indicador "Stock disponible" en el detalle de un producto;
`FN_VALIDAR_COMPRA` → aviso de validación en una compra en borrador;
`FN_VALIDAR_STOCK_VENTA` → aviso de existencias en una venta y al aprobar un pago;
`FN_COMISION_VENDEDOR` → página `/comisiones`.

Del modelo EER: generalización (USUARIO → CLIENTE/EMPLEADO → VENDEDOR/ADMINISTRADOR),
agregación (SUMINISTRO), exclusividad (MOVIMIENTO_INVENTARIO: compra XOR venta, CHECK),
dominio dinámico (CATEGORIA) y estático (estados de VENTA, CHECK).

---

## 3. Para entender y sustentar (lo importante)

### 3.1 ¿Qué es una función "con cursor"?
Un cursor es un puntero que recorre, fila por fila, el resultado de un SELECT.
Usamos las tres formas que suele preguntar la profe:

- **Explícito con OPEN/FETCH/CLOSE** (`FN_STOCK_DISPONIBLE_PRODUCTO`): declaras
  `CURSOR c IS SELECT…`, lo abres, haces `FETCH` en un `LOOP` y sales con
  `EXIT WHEN c%NOTFOUND`. Hay que cerrarlo incluso si hay error (por eso el
  `IF c%ISOPEN THEN CLOSE` en el `EXCEPTION`).
- **Explícito con %ROWTYPE** (`FN_VALIDAR_STOCK_VENTA`): la variable `r c_lineas%ROWTYPE`
  tiene automáticamente las columnas del cursor.
- **Parametrizado + FOR…IN** (`FN_VALIDAR_COMPRA`, `FN_COMISION_VENDEDOR`): el cursor
  recibe parámetros (`c_ventas(cp_vendedor, cp_inicio, cp_fin)`) y el `FOR r IN c(...)`
  lo abre, recorre y cierra solo.

Pregunta típica: *"¿por qué no un simple SUM?"* — Porque el cursor permite decidir
**fila por fila** (p. ej. en `FN_VALIDAR_COMPRA` cada línea puede fallar por un motivo
distinto y se arma un mensaje con todos los problemas).

### 3.2 ¿Qué hace que algo sea una "regla de negocio con transacción"?
Una transacción es un grupo de cambios que se guardan **todos o ninguno**. El patrón
de los 4 procedimientos de `PKG_TRANSACCIONES` es siempre el mismo:

```sql
SAVEPOINT sp_x;               -- punto de regreso
  ... varios INSERT/UPDATE o llamadas a paquetes ...
COMMIT;                        -- si todo salió bien, se guarda
EXCEPTION WHEN OTHERS THEN
  ROLLBACK TO sp_x;            -- si algo falló, se deshace todo lo de arriba
  RAISE;                       -- y se avisa a la aplicación
```

- **Los paquetes CRUD no hacen COMMIT** a propósito: así se pueden combinar dentro de
  una transacción mayor. Quien decide cuándo confirmar es `PKG_TRANSACCIONES`.
- `TX_APROBAR_PAGO` tiene un caso interesante: si falta stock hace `ROLLBACK`, luego
  marca el pago como RECHAZADO y hace `COMMIT` de ese rechazo. Es una **decisión de
  negocio**: el rechazo debe quedar registrado aunque la aprobación se haya deshecho.
- `TX_REGISTRAR_EMPLEADO` protege la **generalización total y disjunta**: nunca puede
  quedar un EMPLEADO sin subtipo ni un USUARIO sin EMPLEADO.

Demostración en vivo: en `/usuarios` registra un empleado con el correo
`ana@hidefit.test` → error "correo ya registrado" y no aparece ningún usuario nuevo.

### 3.3 ¿Cómo encajan triggers y transacciones?
Ejemplo de aprobar un pago (`/pagos`):

1. `TX_APROBAR_PAGO` → `SAVEPOINT`
2. `FN_VALIDAR_STOCK_VENTA` revisa cada línea (cursor)
3. `PKG_APP_CHECKOUT.APROBAR_PAGO` → pago APROBADO y venta PAGADO
   → **`TRG_VENTA_TRANSICION`** verifica que la transición sea válida y que los pagos cubran el total
4. Se insertan movimientos SALIDA → **`TRG_MOVIMIENTO_STOCK`** resta stock, impide
   stock negativo y crea una alerta si queda bajo el mínimo
5. `COMMIT` — si cualquier paso falló, `ROLLBACK TO SAVEPOINT`

### 3.4 ¿Por qué Java no tiene SQL?
`OracleGateway` solo arma llamadas `{call PAQUETE.PROC(?,?)}` o `{? = call FN(?)}`.
Ventajas que pueden decir: las reglas no se saltan aunque alguien use otra app,
se evita inyección SQL (parámetros enlazados y nombres validados con una expresión
regular), y la lógica se prueba directamente en SQL Developer.
Los errores `RAISE_APPLICATION_ERROR(-20xxx, 'mensaje')` llegan a la pantalla tal cual.

### 3.5 Seguridad
- Contraseñas con **BCrypt**: Oracle solo guarda el hash; Java compara con
  `BCryptPasswordEncoder.matches`. Nunca se envía la clave en texto plano a Oracle.
- Permisos verificados en el **backend** (`BaseController.requerir`), no solo
  ocultando menús. Un vendedor solo abre sus ventas (`PKG_APP_SEGURIDAD.VERIFICAR_VENDEDOR`)
  y un cliente solo sus pedidos (`VERIFICAR_PROPIEDAD`).

---

## 4. Guion sugerido de demostración (20 min)

1. **Cliente** (`ana@`): tienda → agregar al carrito → confirmar envío → solicitar pago.
2. **Admin** (`admin@`): `/pagos` → aprobar (TX + 2 triggers). Ver stock bajar en `/inventario`.
3. Admin: `/compras` → nueva compra → agregar línea con precio muy alto → ver
   `FN_VALIDAR_COMPRA` advertir → corregir → aprobar → stock sube, alerta se cierra.
4. Admin: `/productos` → registrar producto completo con SKU `ab` → error del trigger
   y nada queda creado (rollback). Repetir con SKU válido.
5. Admin: `/usuarios` → registrar vendedor → `/comisiones`.
6. `/reportes` → cambiar fechas y el mínimo del HAVING.
7. Admin: abrir un producto (stock disponible), una compra en borrador (validación) y `/comisiones`.
8. Vendedor (`luis@`): `/ventas` → venta de mostrador → intentar marcar ENTREGADO
   sin pasar por ENVIADO → error de `TRG_VENTA_TRANSICION`.

---

## 5. Estructura

```
database/                 scripts Oracle (ver tabla de instalación)
src/main/java/.../datos   OracleGateway (único acceso a Oracle), DatosException
src/main/java/.../web     sesión, permisos, formatos, mapa de integrantes
src/main/java/.../controlador
    AuthController            login BCrypt, registro de clientes
    CatalogoController        Britney
    ProveedorCompraController David
    TiendaController          Carlos Andrés (cliente: carrito/checkout)
    VentaController           Carlos Andrés (empleado: ventas y pagos)
    UsuarioController         Sara (usuarios, empleados, comisiones, inventario)
    ReporteSqlController      reportes de negocio
src/main/resources/templates  vistas Thymeleaf (fragmentos.html: layout, iconos y componentes)
src/main/resources/static     design system (css/hidefit.css), interacciones (js/app.js) y fuente Geist
```
