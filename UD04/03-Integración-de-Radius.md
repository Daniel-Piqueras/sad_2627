# Memoria Técnica - Práctica 3: Integración de Autenticación Centralizada (OpenVPN + FreeRADIUS)

**Módulo:** Seguridad y Alta Disponibilidad (ASIX 0378)  
**Escenario:** Infraestructura aislada en red interna (`Seguridad` / `Seguridad-ext`)  

---

## 1. Arquitectura y Topología del Laboratorio

El objetivo de esta práctica es dotar al acceso remoto VPN de un esquema de **autenticación multifactor (MFA)** combinando dos capas independientes de validación:
1. **Capa de Transporte (TLS / PKI):** Validación mutua mediante certificados digitales X.509 firmados por la Autoridad Certificadora interna (`Torrent S.L. VPN CA`) y comprobación activa de listas de revocación (**CRL**).
2. **Capa de Usuario (AAA / RADIUS):** Verificación de credenciales nominales (`User-Name` / `User-Password`) y registro de auditoría (*Accounting*) mediante la integración de `radiusplugin` en OpenVPN contra un servidor centralizado FreeRADIUS.

### Direccionamiento y Nodos Implicados

| Nodo | Función en la Infraestructura | Interfaz / Red Interna | Dirección IP |
| :--- | :--- | :--- | :--- |
| **`Cliente`** | Equipo remoto de mantenimiento | Red Externa (`Seguridad-ext`) / Túnel (`tun0`) | `203.0.113.50` / `10.8.0.2` |
| **`SRV-VPN`** | Concentrador OpenVPN y cliente NAS RADIUS | `Seguridad-ext` / `Seguridad` / `tun0` | `203.0.113.10` / `10.0.20.1` / `10.8.0.1` |
| **`srv-radius`** | Servidor centralizado AAA (FreeRADIUS 3.0) | Red Interna (`Seguridad`) | `10.0.20.40` |
| **`srv-hmi`** | Servidor interno industrial (destino de prueba) | Red Interna (`Seguridad`) | `10.0.20.20` |
| **`SRV-ca`** | Autoridad Certificadora (offline tras emisión/CRL) | Red Interna (`Seguridad` - temporal) | `10.0.20.99` |

---

## 2. Despliegue y Configuración de FreeRADIUS (`srv-radius`)

### 2.1. Alta del Cliente NAS (`clients.conf`)
Se registra el concentrador OpenVPN (`SRV-VPN`) como dispositivo NAS autorizado para enviar peticiones de autenticación (puerto UDP `1812`) y contabilidad (puerto UDP `1813`) utilizando un secreto compartido robusto:

```text
client dmz-vpn {
    ipaddr    = 10.0.20.1
    secret    = lahs74lbBHc0LteMmIyyu9aGmw1CFG1H
    shortname = dmz-vpn
}
```

### 2.2. Definición de Usuarios y Parámetros de Sesión (`authorize`)
En `/etc/freeradius/3.0/mods-config/files/authorize` se definen los perfiles nominales de los técnicos autorizados:

```text
tecnico01   Cleartext-Password := "ClaveSegura_Tec01"
            Service-Type = Framed-User,
            Framed-Protocol = PPP

tecnico02   Cleartext-Password := "ClaveSegura_Tec02!"
            Service-Type = Framed-User,
            Framed-Protocol = PPP
```

### 2.3. Validación Local y Modo Depuración
Se verifica el correcto funcionamiento de FreeRADIUS mediante pruebas locales con `radtest` y supervisión en tiempo real a través de `freeradius -X`.

![Validación de FreeRADIUS y carga de configuración](capturas/01_freeradius_config_radtest.png)

---

## 3. Integración OpenVPN con RADIUS (`SRV-VPN` y `Cliente`)

### 3.1. Configuración del Plugin RADIUS (`/etc/openvpn/server/radiusplugin.cnf`)
Se configura la interfaz de comunicación entre OpenVPN y `srv-radius` (`10.0.20.40`), estableciendo los tiempos de espera (`retry=1`, `wait=1`) y exigiendo contabilidad estricta (`nonfatalaccounting=false`):

```ini
NAS-Identifier=dmz-vpn
Service-Type=5
Framed-Protocol=1
NAS-Port-Type=5
NAS-IP-Address=10.0.20.1
OpenVPNConfig=/etc/openvpn/server/server.conf
subnet=255.255.255.0
overwriteccfiles=false
nonfatalaccounting=false

server
{
    acctport=1813
    authport=1812
    name=10.0.20.40
    retry=1
    wait=1
    sharedsecret=lahs74lbBHc0LteMmIyyu9aGmw1CFG1H
}
```

### 3.2. Directivas del Servidor OpenVPN (`/etc/openvpn/server/server.conf`)
En `server.conf` se vincula la librería compartida `radiusplugin.so`, se exige certificado de cliente válido y se mantiene activa la verificación de revocación (`crl-verify`):

```text
crl-verify /etc/openvpn/server/crl.pem
plugin /usr/lib/openvpn/radiusplugin.so /etc/openvpn/server/radiusplugin.cnf
verify-client-cert require
```

![Arranque de OpenVPN con radiusplugin y CRL cargados](capturas/02_srv_vpn_inicio_plugin_crl.png)

### 3.3. Adaptación del Perfil del Cliente (`tecnico03.ovpn`)
En el equipo cliente se añaden las directivas `auth-user-pass` y `auth-nocache` para forzar la solicitud interactiva de usuario y contraseña en cada conexión sin almacenar credenciales en memoria:

```text
auth-user-pass
auth-nocache
```

![Configuración del perfil del cliente con auth-user-pass y auth-nocache](capturas/03_cliente_ovpn_auth_user_pass.png)

---

## 4. Batería de Pruebas y Resultados Obtenidos

### Prueba 1: Autenticación Válida de Doble Factor y Accounting
* **Procedimiento:** Conexión desde `Cliente` utilizando el certificado válido `tecnico03.ovpn` e introduciendo las credenciales de `tecnico01` (`ClaveSegura_Tec01`). Posteriormente se verifica conectividad ICMP contra la red interna (`10.0.20.20`) y se finaliza la sesión con `Ctrl+C`.
* **Resultado:**
  1. `SRV-VPN` valida la cadena TLS y delega la autenticación a `10.0.20.40`.
  2. `srv-radius` responde con `Access-Accept` e inmediatamente registra el inicio de sesión mediante `Accounting-Request (Acct-Status-Type = Start)`.
  3. El cliente obtiene la dirección `10.8.0.2/24` en `tun0` y alcanza los recursos internos. Al desconectar, RADIUS registra `Accounting-Request (Acct-Status-Type = Stop)` con la duración y volumen de tráfico de la sesión.

![Conexión VPN exitosa con credenciales válidas de tecnico01](capturas/04_prueba1_cliente_conexion_valida.png)

![Logs de Access-Accept y Accounting en srv-radius](capturas/05_prueba1_radius_accept_accounting.png)

---

### Prueba 2: Rechazo por Contraseña Errónea
* **Procedimiento:** Intento de conexión con `tecnico03.ovpn` introduciendo el usuario `tecnico01` junto con una contraseña incorrecta.
* **Resultado:** FreeRADIUS evalúa el atributo `User-Password`, detecta que no coincide con la clave almacenada y devuelve `Access-Reject`. OpenVPN transmite `AUTH: Received control message: AUTH_FAILED` al cliente, abortando la creación de la interfaz `tun0`.

![Rechazo de autenticación por contraseña incorrecta](capturas/06_prueba2_rechazo_password_erronea.png)

---

### Prueba 3: Discrepancia de Identidad (Certificado `CN=tecnico03` vs Usuario `tecnico02`)
* **Procedimiento:** Conexión utilizando el perfil cuyo certificado X.509 tiene `CN=tecnico03`, pero autenticándose en la capa RADIUS con el usuario `tecnico02` y su contraseña válida (`ClaveSegura_Tec02!`).
* **Resultado:** El túnel VPN se establece correctamente (`Initialization Sequence Completed`).
* **Análisis Técnico:** Por defecto, OpenVPN valida la autenticidad del certificado en la fase TLS de forma desacoplada respecto a la verificación de credenciales que realiza `radiusplugin` en la fase de usuario. Como no existe ninguna directiva de enlace explícito (como `--username-as-common-name` o un script `client-connect` que compare `common_name` con `username`), el sistema acepta la combinación mientras ambos factores sean válidos por separado. En los registros de auditoría queda constancia de la dualidad: `CN=tecnico03` en el log de OpenVPN y `User-Name = "tecnico02"` en el *Accounting* de FreeRADIUS.

![Establecimiento del túnel con discrepancia entre CN del certificado y usuario RADIUS](capturas/07_prueba3_discrepancia_identidad.png)

---

### Prueba 4: Certificado Revocado (CRL) con Credenciales RADIUS Válidas
* **Procedimiento:** Se revoca el certificado de `tecnico01` en `SRV-ca` (`./easyrsa revoke tecnico01` y `./easyrsa gen-crl`), se actualiza `/etc/openvpn/server/crl.pem` en `SRV-VPN` y se intenta conectar usando `~/tecnico01.ovpn` con credenciales RADIUS válidas.
* **Resultado:** `SRV-VPN` bloquea el acceso durante el *handshake* TLS (`VERIFY ERROR: depth=0, error=certificate revoked: CN=tecnico01`). Ni siquiera se llega a generar una petición `Access-Request` hacia `srv-radius`.
* **Análisis Técnico:** Demuestra el principio de **defensa en profundidad**: la revocación criptográfica actúa como primera barrera perimetral, impidiendo el acceso de certificados comprometidos aunque el atacante conozca una contraseña válida.

![Verificación de CRL con certificado revocado y rechazo en TLS](capturas/08_prueba4_rechazo_crl_revocado.png)

---

### Prueba 5: Comportamiento *Fail-Closed* ante Caída de `srv-radius`
* **Procedimiento:** Se detiene por completo el servidor `srv-radius` (`poweroff` / parada del servicio `freeradius`) y se intenta establecer una conexión desde `Cliente` utilizando `tecnico03.ovpn` y las credenciales válidas de `tecnico01`.
* **Resultado:**
  1. En `SRV-VPN`, `radiusplugin` envía el `Access-Request` a `10.0.20.40:1812` y, tras agotar los reintentos (`Got no response from radius server`), devuelve `status=1` (`BACKGROUND AUTH: Auth failed!`).
  2. En `Cliente`, la sesión recibe `AUTH: Received control message: AUTH_FAILED` y el proceso finaliza (`SIGTERM[soft,auth-failure]`).

![Fallo controlado en el cliente al caer el servidor RADIUS](capturas/09_prueba5_fail_closed_cliente.png)

![Registro de timeout de RADIUS-PLUGIN en SRV-VPN (Fail-Closed)](capturas/10_prueba5_fail_closed_srv_vpn.png)

---

## 5. Conclusiones Técnicas

1. **Modelo de Seguridad *Fail-Closed*:** La integración mediante `radiusplugin` garantiza una postura de seguridad estricta (*fail-closed*). Ante una indisponibilidad del servidor de autenticación centralizada (`srv-radius`), el concentrador VPN deniega por defecto cualquier intento de conexión en lugar de degradar el control de acceso permitiendo el paso solo con certificado (*fail-open*).
2. **Separación de Funciones (PKI vs AAA):** Mientras que la PKI y las listas CRL permiten gestionar el ciclo de vida de los dispositivos y revocar accesos de forma inmediata a nivel de transporte TLS, RADIUS centraliza la gestión de identidades nominales y proporciona trazabilidad completa (*Accounting*) sobre quién se conecta, desde qué IP y durante cuánto tiempo.
3. **Control de Vinculación de Identidad:** La Prueba 3 evidencia que, en entornos de producción críticos, es recomendable reforzar la política de identidad vinculando el `Common Name` del certificado con el `User-Name` de RADIUS (mediante scripts de validación en `client-connect` o atributos `Class`/`Reply-Message`), evitando que un técnico pueda utilizar su certificado corporativo junto con las credenciales de otro compañero.

---

## Anexo: Índice de Capturas a Renombrar

Para que todas las imágenes enlacen automáticamente en este documento, crea una carpeta llamada `capturas/` junto al archivo `.md` y renombra tus capturas con los siguientes nombres exactos:

1. `01_freeradius_config_radtest.png` — Prueba local `radtest` / estado del servicio `freeradius`.
2. `02_srv_vpn_inicio_plugin_crl.png` — Salida de `journalctl -u openvpn-server@server` mostrando `PLUGIN_INIT` y `CRL: loaded`.
3. `03_cliente_ovpn_auth_user_pass.png` — Comprobación con `grep` de `auth-user-pass` y `auth-nocache` en `tecnico03.ovpn`.
4. `04_prueba1_cliente_conexion_valida.png` — Terminal del cliente conectando con `tecnico01` (`Initialization Sequence Completed`).
5. `05_prueba1_radius_accept_accounting.png` — Salida de `freeradius -X` mostrando `Access-Accept` y `Accounting-Request`.
6. `06_prueba2_rechazo_password_erronea.png` — Salida de `AUTH_FAILED` en cliente / `Access-Reject` en RADIUS.
7. `07_prueba3_discrepancia_identidad.png` — Conexión con `tecnico03.ovpn` usando credenciales de `tecnico02`.
8. `08_prueba4_rechazo_crl_revocado.png` — Comprobación de `openssl crl` / rechazo por certificado revocado (`tecnico01.ovpn`).
9. `09_prueba5_fail_closed_cliente.png` — Salida del cliente mostrando `AUTH_FAILED` con `srv-radius` apagado.
10. `10_prueba5_fail_closed_srv_vpn.png` — Log de `SRV-VPN` mostrando `Got no response from radius server` y `status=1`.
