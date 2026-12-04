# Práctica 2 · Pasarela de acceso con OpenVPN y Easy-RSA

**Módulo:** 0378 Seguridad y Alta Disponibilidad · 2º ASIX · RA3 (criterios d, e y f)  
**Alumno:** Daniel Piqueras Burriel  
**Entorno:** Torrent S.L. (`vpn.torrent.local`)

---

# Parte 0 · La red del laboratorio

## 0.1 Adaptadores en VirtualBox y direccionamiento IP

Se configuraron las máquinas virtuales con un adaptador de gestión (NAT / Solo anfitrión, desconectado durante las pruebas de aislamiento) y adaptadores de tipo **Red interna** (`net-externa` y `net-lan`):

| Máquina | Red `net-externa` | Red `net-lan` | Túnel VPN (`tun0`) | Función en la infraestructura |
| :--- | :--- | :--- | :--- | :--- |
| **`srv-ca`** | — | `10.0.20.30/24` | — | Autoridad Certificadora (Easy-RSA). Firma certificados y se apaga. |
| **`dmz-vpn`** (`srv-vpn`) | `203.0.113.10/24` | `10.0.20.1/24` | `10.8.0.1/24` | Pasarela OpenVPN y cortafuegos (`nftables`) entre ambas redes. |
| **`srv-hmi`** | — | `10.0.20.20/24` | — | Servidor HMI industrial protegido en la red interna. |
| **`Cliente`** (`cliente-srv`) | `203.0.113.50/24` | — | `10.8.0.2/24` | Equipo del técnico externo (`tecnico01`). |

Verificación de relojes sincronizados (`date`) y conectividad local en cada segmento:

```bash
ping -c 2 203.0.113.10    # Desde Cliente hacia dmz-vpn (net-externa)
ping -c 2 10.0.20.20      # Desde dmz-vpn hacia srv-hmi (net-lan)
```

## 0.3 Ruta de retorno en `srv-hmi`

Dado que `dmz-vpn` no realiza NAT (para conservar la IP origen `10.8.0.x` del técnico en los registros del HMI), se añadió en `srv-hmi` la ruta estática de retorno hacia la subred del túnel:

```bash
sudo ip route add 10.8.0.0/24 via 10.0.20.1
```

## 0.4 Prueba previa: sin VPN no se llega al HMI (Entrega 0)

Con los adaptadores de gestión desconectados en VirtualBox, se comprobó desde el cliente que no existe conectividad directa hacia `srv-hmi` (`10.0.20.20`):

```bash
ip -br a
ping -c 2 10.0.20.20
```

Resultado:

```text
ping: connect: Network is unreachable
```

*(Captura adjunta de `ip -br a` y del `ping -c 2 10.0.20.20` fallando sin VPN).*

---

# Parte 1 · Montar la CA con Easy-RSA y emitir los certificados

## 1.1 y 1.2 Inicialización de la PKI y creación de la CA en `srv-ca`

En `srv-ca` (`10.0.20.30`) se instaló `easy-rsa`, se preparó el directorio `~/easy-rsa-ca` y se generó la CA raíz protegida por contraseña:

```bash
sudo apt update && sudo apt install -y easy-rsa
make-cadir ~/easy-rsa-ca
cd ~/easy-rsa-ca
./easyrsa init-pki
./easyrsa build-ca
# Common Name: Torrent S.L. VPN CA
```

Inspección del certificado raíz generado:

```bash
openssl x509 -in pki/ca.crt -noout -subject -dates -ext basicConstraints,keyUsage
```

Resultado:

```text
subject=CN = Torrent S.L. VPN CA
X509v3 Basic Constraints: critical
    CA:TRUE
X509v3 Key Usage: critical
    Certificate Sign, CRL Sign
```

La clave privada `pki/private/ca.key` permanece exclusivamente en `srv-ca` y nunca abandona esta máquina.

## 1.3 Certificado de la pasarela (`vpn-gw`)

1. **En `dmz-vpn`:** generación de la clave privada local (`vpn-gw.key`) y de la petición de firma (`vpn-gw.req`):

```bash
make-cadir ~/easy-rsa && cd ~/easy-rsa
./easyrsa init-pki
./easyrsa gen-req vpn-gw nopass
# Common Name: vpn.torrent.local
```

2. **En `srv-ca`:** importación de `vpn-gw.req` y firma con el perfil `server` y el SAN correspondiente a su nombre e IP externa:

```bash
cd ~/easy-rsa-ca
./easyrsa import-req /tmp/vpn-gw.req vpn-gw
./easyrsa --subject-alt-name="DNS:vpn.torrent.local,IP:203.0.113.10" sign-req server vpn-gw
```

## 1.4 Certificado del cliente (`tecnico01`)

1. **En `Cliente` (`cliente-srv`):** generación de la clave privada local (`tecnico01.key`) y de la petición (`tecnico01.req`):

```bash
make-cadir ~/easy-rsa && cd ~/easy-rsa
./easyrsa init-pki
./easyrsa gen-req tecnico01 nopass
# Common Name: tecnico01
```

2. **En `srv-ca`:** importación y firma con el perfil `client`:

```bash
cd ~/easy-rsa-ca
./easyrsa import-req /tmp/tecnico01.req tecnico01
./easyrsa sign-req client tecnico01
```

## 1.5 Lista de revocación inicial (CRL) y Entrega 1

Generación de la CRL inicial en `srv-ca`:

```bash
./easyrsa gen-crl
openssl crl -in pki/crl.pem -noout -nextupdate
```

### Comprobaciones de la Entrega 1

```bash
openssl verify -CAfile pki/ca.crt pki/issued/vpn-gw.crt
openssl x509 -in pki/issued/vpn-gw.crt -noout -ext extendedKeyUsage,subjectAltName

openssl verify -CAfile pki/ca.crt pki/issued/tecnico01.crt
openssl x509 -in pki/issued/tecnico01.crt -noout -ext extendedKeyUsage

cat pki/index.txt
```

Resultado:

```text
pki/issued/vpn-gw.crt: OK
X509v3 Extended Key Usage:
    TLS Web Server Authentication
X509v3 Subject Alternative Name:
    DNS:vpn.torrent.local, IP Address:203.0.113.10

pki/issued/tecnico01.crt: OK
X509v3 Extended Key Usage:
    TLS Web Client Authentication
```

**Diferencias entre `x509-types/server` y `x509-types/client` y por qué importan:**  
`x509-types/server` establece `extendedKeyUsage = serverAuth` y `keyUsage = digitalSignature, keyEncipherment`, mientras que `x509-types/client` fija `extendedKeyUsage = clientAuth` y `keyUsage = digitalSignature`. Esta separación impide que un técnico use su certificado válido para montar un servidor VPN falso y realizar un ataque *Man-in-the-Middle* (bloqueado por `remote-cert-tls server`), o que un certificado de servidor sea reutilizado para autenticarse como cliente (`remote-cert-tls client`).

## 1.6 Distribución de ficheros y apagado de `srv-ca`

Se copiaron `ca.crt`, `vpn-gw.crt` y `crl.pem` hacia `dmz-vpn`, y `ca.crt` junto con `tecnico01.crt` hacia `Cliente`. Ninguna clave privada salió de su máquina de origen y `srv-ca` fue apagada tras completar las firmas.

---

# Parte 2 · La pasarela `dmz-vpn`

## 2.1 Instalación de OpenVPN y activación del reenvío IP

```bash
sudo apt update && sudo apt install -y openvpn nftables
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-forward.conf
sudo sysctl --system
sysctl net.ipv4.ip_forward
```

Resultado: `net.ipv4.ip_forward = 1`, habilitando el encaminamiento entre `tun0` (`10.8.0.0/24`) y `net-lan` (`10.0.20.0/24`).

## 2.2 y 2.3 Colocación de certificados y clave del canal de control (`ta.key`)

```bash
sudo mkdir -p /etc/openvpn/server
sudo cp ~/ca.crt ~/vpn-gw.crt ~/crl.pem /etc/openvpn/server/
sudo cp ~/easy-rsa/pki/private/vpn-gw.key /etc/openvpn/server/
cd /etc/openvpn/server
sudo openvpn --genkey secret ta.key
sudo chmod 600 /etc/openvpn/server/vpn-gw.key /etc/openvpn/server/ta.key
sudo chmod 644 /etc/openvpn/server/crl.pem
```

*(Nota: `crl.pem` lleva permisos `644` porque OpenVPN renuncia a `root` tras arrancar y ejecuta como `user nobody`, necesitando volver a leer la lista CRL en cada nueva conexión).*

## 2.4 Configuración de `/etc/openvpn/server/server.conf`

```text
port 1194
proto udp
dev tun
topology subnet
server 10.8.0.0 255.255.255.0
push "route 10.0.20.0 255.255.255.0"

ca ca.crt
cert vpn-gw.crt
key vpn-gw.key
dh none
tls-auth ta.key 0
remote-cert-tls client
crl-verify crl.pem

cipher AES-256-GCM
auth SHA256
tls-version-min 1.2

user nobody
group nogroup
persist-key
persist-tun
keepalive 10 120
verb 3
```

*(Nota: Durante la edición inicial se depuró una marca residual `EOF` al final del fichero mediante `sudo sed -i '/EOF/d' /etc/openvpn/server/server.conf`, logrando un arranque limpio del servicio).*

## 2.5 Arranque y comprobación del servicio (Entrega 2)

```bash
sudo systemctl enable --now openvpn-server@server
systemctl status openvpn-server@server --no-pager
ip -br a show tun0
sudo ss -ulpn | grep 1194
```

Resultado:

```text
active (running) — Status: "Initialization Sequence Completed"
tun0             UNKNOWN        10.8.0.1/24
UNCONN 0      0            0.0.0.0:1194       0.0.0.0:*    users:(("openvpn",pid=...,fd=...))
```

---

# Parte 3 · Cortafuegos mínimo en la pasarela (`nftables`)

Se aplicó una política restrictiva por defecto (`policy drop`) en las cadenas `input` y `forward` de `/etc/nftables.conf` en `dmz-vpn` para permitir únicamente el tráfico necesario hacia el servicio VPN (`1194/udp`) y limitar el acceso desde el túnel (`tun0`) exclusivamente al servidor `srv-hmi` (`10.0.20.20`) por SSH (`22/tcp`) e ICMP:

```nft
#!/usr/sbin/nft -f
flush ruleset

define EXT  = "enp0s8"
define LAN  = "enp0s9"
define MGMT = "enp0s3"
define VPN  = "tun0"
define HMI  = 10.0.20.20

table inet filter {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    iif "lo" accept
    iifname $EXT udp dport 1194 accept
    iifname { $LAN, $MGMT } tcp dport 22 accept
    iifname $VPN icmp type echo-request accept
  }

  chain forward {
    type filter hook forward priority 0; policy drop;
    ct state established,related accept
    iifname $VPN oifname $LAN ip daddr $HMI tcp dport 22 accept
    iifname $VPN oifname $LAN ip daddr $HMI icmp type echo-request accept
  }
}
```

Validación, carga y comprobación (Entrega 3):

```bash
sudo nft -c -f /etc/nftables.conf
sudo nft -f /etc/nftables.conf
sudo systemctl enable --now nftables
sudo nft list ruleset
```

---

# Parte 4 · Configuración del cliente (`cliente-srv`)

En `cliente-srv` (`203.0.113.50`) se transfirió `ta.key` desde `dmz-vpn` mediante `scp` y se creó el perfil unificado `~/tecnico01.ovpn` con permisos restrictivos (`chmod 600 ~/tecnico01.ovpn`), embebiendo los bloques `<ca>`, `<cert>`, `<key>` y `<tls-auth>`:

```text
client
dev tun
proto udp
remote 203.0.113.10 1194
resolv-retry infinite
nobind
persist-key
persist-tun
remote-cert-tls server
cipher AES-256-GCM
auth SHA256
key-direction 1
verb 3

<ca>
# Certificado ca.crt de Torrent S.L. VPN CA
</ca>

<cert>
# Certificado tecnico01.crt
</cert>

<key>
# Clave privada tecnico01.key
</key>

<tls-auth>
# Clave compartida ta.key
</tls-auth>
```

Arranque del túnel con los adaptadores de gestión desconectados:

```bash
sudo openvpn --config ~/tecnico01.ovpn
```

---

# Parte 5 · Comprobar que funciona (Entrega 4)

Con el túnel establecido (`Initialization Sequence Completed` y `TLSv1.3 TLS_AES_256_GCM_SHA384`), se ejecutaron desde una segunda terminal en `cliente-srv` las comprobaciones de red y acceso:

```bash
ip -br a show tun0
ip route
ping -c 2 10.8.0.1
ping -c 2 10.0.20.20
ssh USUARIO@10.0.20.20
```

Resultados obtenidos:

```text
tun0             UP             10.8.0.2/24
10.0.20.0/24 via 10.8.0.1 dev tun0 metric 200
10.8.0.0/24 dev tun0 proto kernel scope link src 10.8.0.2

--- 10.8.0.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss

--- 10.0.20.20 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss
```

* En `dmz-vpn` (`journalctl -u openvpn-server@server`), quedó registrado el inicio de sesión autenticado bajo el CN `tecnico01` desde `203.0.113.50` con IP virtual `10.8.0.2`.
* Al conectar por `ssh USUARIO@10.0.20.20`, el servidor `srv-hmi` solicitó tanto la contraseña del usuario como el código de segundo factor (2FA), verificando la defensa en profundidad.

---

# Parte 6 · Pruebas de ataque y defensa

## 6.1 La ruta no es un control de acceso (Entrega 5)

Con la VPN conectada en `cliente-srv`, se intentó alcanzar `srv-ca` (`10.0.20.30`) y una red adicional inyectada manualmente en la tabla de rutas del cliente:

```bash
ping -c 2 10.0.20.30
nmap -Pn -p 22 10.0.20.30
nmap -Pn -p 22 10.0.20.20

sudo ip route add 192.168.99.0/24 dev tun0
ping -c 2 192.168.99.1
```

Resultado:

* `ping` a `10.0.20.30`: `100% packet loss`.
* `nmap -Pn -p 22 10.0.20.30`: estado `filtered`.
* `nmap -Pn -p 22 10.0.20.20`: estado `open`.
* `ping` a `192.168.99.1`: `100% packet loss`.

**Explicación:** Aunque la tabla de rutas del cliente envíe cualquier paquete de `10.0.20.0/24` (o de rutas añadidas manualmente) hacia `tun0`, la pasarela `dmz-vpn` aplica su cadena `forward` con política por defecto `drop` y únicamente reenvía paquetes provenientes de `tun0` cuyo destino exacto sea `10.0.20.20` (`srv-hmi`) en los puertos permitidos.

## 6.2 Qué ve un atacante en el cable (Entrega 6)

Captura de tráfico en la interfaz externa (`net-externa`) frente a la interfaz virtual del túnel (`tun0`) en `dmz-vpn` durante una sesión SSH hacia `srv-hmi`:

```bash
sudo tcpdump -i enp0s8 -n udp port 1194 -c 20
sudo tcpdump -i tun0 -n -c 20
```

**Explicación de la diferencia (confidencialidad):**  
En la interfaz externa (`enp0s8`) un atacante solo observa datagramas UDP cifrados entre las IPs públicas/externas (`203.0.113.50` y `203.0.113.10:1194`), sin poder ver la dirección privada del HMI (`10.0.20.20`), las IPs del túnel (`10.8.0.x`) ni el contenido de la sesión. En cambio, en `tun0` (ya descifrado dentro de la pasarela) se ven los paquetes IP reales entre `10.8.0.2` y `10.0.20.20:22`.

## 6.3 Revocar un certificado (Entrega 7)

Simulando el robo del equipo del técnico, se encendió `srv-ca`, se revocó el certificado `tecnico01` y se regeneró `crl.pem`:

```bash
cd ~/easy-rsa-ca
./easyrsa revoke tecnico01
./easyrsa gen-crl
ls pki/revoked/certs_by_serial/
cat pki/index.txt
```

Comprobación criptográfica con `openssl verify`:

```bash
openssl verify -crl_check -CAfile pki/ca.crt -CRLfile pki/crl.pem pki/revoked/certs_by_serial/<NUMERO_SERIE>.crt
```

Resultado:

```text
error 23 at 0 depth lookup: certificate revoked
```

Y en `pki/index.txt` la entrada de `CN=tecnico01` pasó a comenzar por `R` (revocado). Tras copiar el nuevo `crl.pem` a `/etc/openvpn/server/crl.pem` en `dmz-vpn` y reconectar el cliente:

```bash
sudo journalctl -u openvpn-server@server -n 30 --no-pager | grep -i revoked
```

El servidor rechazó el *handshake* TLS mostrando el error de certificado revocado en el registro, impidiendo el acceso sin necesidad de reiniciar OpenVPN ni regenerar los certificados del resto de la infraestructura.

---

# Parte 7 · Preguntas de reflexión

1. **Un atacante roba `tecnico01.key`. ¿Qué puede hacer y qué le falta para entrar?**  
   Con `tecnico01.key` en su poder, el atacante podría suplantar la identidad del técnico en el túnel VPN **siempre que también disponga** del certificado público `tecnico01.crt`, del certificado raíz `ca.crt`, de la clave compartida `ta.key` (necesaria para superar el filtro `tls-auth`/`tls-crypt` del puerto 1194) y de que el certificado no haya sido revocado aún en `crl.pem`. Además, aunque lograra levantar el túnel VPN, solo alcanzaría el puerto 22 de `srv-hmi`, donde todavía le faltarían la contraseña del usuario del sistema y el código de segundo factor (2FA) para entrar en la máquina.

2. **¿Por qué `ca.key` no sale nunca de `srv-ca`? ¿Qué podría hacer alguien que la robara?**  
   Porque `ca.key` es la raíz de confianza de toda la PKI: cualquier máquina que la almacene está expuesta a ser comprometida si permanece conectada a la red. Si un atacante robara `ca.key` (y conociera su contraseña), podría firmar sus propios certificados falsos tanto de cliente como de servidor, suplantar la pasarela `dmz-vpn` o crear técnicos autorizados invisibles, obligando a destruir toda la PKI, redistribuir una nueva CA raíz y reemitir todos los certificados de la empresa.

3. **¿Qué ocurre si la CRL caduca y nadie la renueva?**  
   Por seguridad (*fail-closed*), OpenVPN considera inválida una lista de revocación cuya fecha `nextUpdate` ya ha pasado porque no puede garantizar qué certificados han sido revocados desde entonces. Como consecuencia, el servidor pasará a **rechazar absolutamente todas las conexiones entrantes** de todos los clientes (incluso de los técnicos legítimos con certificados vigentes) hasta que se genere y despliegue una nueva `crl.pem` en `/etc/openvpn/server/crl.pem`.

4. **La ruta del túnel anunciaba toda la LAN. ¿Por qué eso no era un problema? ¿Qué lo habría convertido en uno?**  
   No era un problema porque una ruta (`push "route 10.0.20.0 255.255.255.0"`) es únicamente una indicación de encaminamiento en el cliente, mientras que el control de acceso real lo ejerce el cortafuegos `nftables` de `dmz-vpn` con su política `drop` que solo permite llegar a `10.0.20.20` (SSH e ICMP). Se habría convertido en un grave problema de seguridad si `dmz-vpn` hubiera tenido `policy accept` en `forward` sin filtrar por IP y puerto de destino, ya que cualquier técnico conectado habría alcanzado `srv-ca` (`10.0.20.30`) u otros servidores internos.

5. **Si cae la propia pasarela, ¿qué consigue el atacante y qué lo frena? Relaciona la respuesta con la DMZ y con los flujos que definiste en la Práctica 1.**  
   Si un atacante compromete `dmz-vpn`, obtiene control sobre la pasarela ubicada en la zona desmilitarizada (DMZ): puede leer `vpn-gw.key` y `ta.key`, interceptar el tráfico que cruza por `tun0` y utilizarla como pivote hacia la red interna. Sin embargo, al estar segmentada en la DMZ y no almacenar `ca.key` (que está aislada en `srv-ca` apagada), el atacante no puede emitir certificados nuevos; además, los flujos definidos entre zonas y los controles propios del destino (como la autenticación SSH con contraseña y 2FA en `srv-hmi`, o un cortafuegos perimetral interno) frenan el movimiento lateral hacia el resto de la planta.

6. **Si firmaras el certificado del técnico con `sign-req server` en lugar de `sign-req client`, ¿qué podría hacer ese técnico que ahora no puede? ¿Qué mecanismo de OpenVPN lo impediría?**  
   Si el certificado de `tecnico01` llevara `extendedKeyUsage = serverAuth`, el técnico podría levantar un servidor OpenVPN falso en la red y hacerse pasar por la pasarela de Torrent S.L. para interceptar conexiones de otros clientes (*Man-in-the-Middle*). Actualmente esto lo impide la combinación de la extensión EKU (`clientAuth` frente a `serverAuth`) junto con las directivas `remote-cert-tls server` en los clientes y `remote-cert-tls client` en la pasarela, que rechazan cualquier certificado cuyo propósito no coincida con su rol.
