# Examen Final CUY5132 — Sistema de Comunicaciones Unificadas con IA

Sistema completo que integra una **central telefónica (Asterisk)**, un **borde de seguridad (SBC Kamailio con TLS/SRTP)**, un **agente virtual conversacional (n8n + IA)** y **contenerización con Docker**, desplegado sobre **AWS**.

Asignatura **CUY5132** · Escuela de Informática y Telecomunicaciones — Duoc UC

---

## 🏗 Arquitectura

```
[ Softphone (MicroSIP/Zoiper) ]
            │  SIP (UDP 5060 / TLS 5061)  + RTP/SRTP
            ▼
[ VM-Kamailio — SBC ]   pública 18.209.87.24 · privada 172.31.5.193
   TLS · rtpengine · ocultamiento de topología · relay a la PBX
            │  red privada AWS (SIP/RTP solo SBC↔PBX)
            ▼
[ VM-Asterisk — PBX ]   pública 52.90.109.22 · privada 172.31.21.103
   Extensiones SIP · Dialplan · IVR de citas (AGI) · MySQL
            │  AGI
            ▼
[ Base de datos de citas (MySQL) ]

+ [ Agente Virtual n8n ]  Slack + voz (ElevenLabs) → IA (OpenRouter)
```

| VM | Rol | IP pública | IP privada |
|---|---|---|---|
| Asterisk | PBX | 52.90.109.22 | 172.31.21.103 |
| Kamailio | SBC | 18.209.87.24 | 172.31.5.193 |

---

## ✅ Estado de los componentes

| Componente | Estado |
|---|---|
| 1. Central Telefónica (Asterisk) + IVR de citas con DTMF | ✅ Funcionando |
| 4. Dockerización de la PBX + llamadas entre participantes | ✅ Funcionando |
| 2. SBC (TLS · rtpengine · topología oculta · Security Groups) | ✅ Seguridad implementada |
| 3. Agente conversacional n8n (Slack + voz IA) | ✅ Funcionando |

---

# Componente 1 — Central Telefónica (Asterisk)

## Instalación
```bash
sudo apt update -y
sudo apt install -y asterisk mariadb-server python3-pip
sudo pip3 install pyst2 mysql-connector-python --break-system-packages
sudo systemctl enable --now asterisk mariadb
```

## Extensiones SIP — `/etc/asterisk/pjsip.conf`
```ini
[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0:5060
external_media_address=52.90.109.22
external_signaling_address=52.90.109.22
local_net=172.31.0.0/16

[endpoint-tpl](!)
type=endpoint
context=citas
disallow=all
allow=ulaw,alaw,g722,gsm
direct_media=no
rtp_symmetric=yes
force_rport=yes

[1001](endpoint-tpl)
auth=1001
aors=1001
[1001]
type=auth
auth_type=userpass
username=1001
password=Ext1001Pass
[1001]
type=aor
max_contacts=1
; (idéntico para 1002 y 1003)
```

## Dialplan — `/etc/asterisk/extensions.conf`
```ini
[citas]
; Llamadas entre participantes
exten => _10XX,1,Dial(PJSIP/${EXTEN},20)
 same => n,Hangup()

; Marcar 100 = IVR de confirmación de cita (AGI)
exten => 100,1,Answer()
 same => n,AGI(citas.py)
 same => n,Hangup()
```

## Base de datos de citas (MySQL)
```sql
CREATE DATABASE clinica;
USE clinica;
CREATE TABLE citas (
  id INT AUTO_INCREMENT PRIMARY KEY,
  telefono VARCHAR(20), paciente VARCHAR(80),
  fecha DATETIME,
  estado ENUM('pendiente','confirmada','cancelada','reprogramar') DEFAULT 'pendiente'
);
CREATE USER 'agi'@'localhost' IDENTIFIED BY 'AgiPass123';
GRANT ALL ON clinica.* TO 'agi'@'localhost';
```

## Script AGI — `/usr/share/asterisk/agi-bin/citas.py`
Atiende, reproduce la cita, captura **DTMF (1=Confirmar, 2=Cancelar, 3=Reprogramar)**, actualiza la BD y escribe el log.
```python
#!/usr/bin/env python3
import sys, datetime
from asterisk.agi import AGI
import mysql.connector

agi = AGI(); agi.answer()
caller = agi.env.get('agi_callerid','') or ''
db = mysql.connector.connect(host='localhost', user='agi',
                             password='AgiPass123', database='clinica')
cur = db.cursor()
cur.execute("SELECT id,paciente,fecha FROM citas WHERE telefono=%s ORDER BY fecha DESC LIMIT 1",(caller,))
row = cur.fetchone()
if not row:
    cur.execute("SELECT id,paciente,fecha FROM citas WHERE estado='pendiente' ORDER BY fecha LIMIT 1")
    row = cur.fetchone()
if not row:
    agi.stream_file('vm-nobodyavail'); agi.hangup(); sys.exit(0)
cita_id, paciente, fecha = row
agi.say_datetime(int(fecha.timestamp()), escape_digits='', format="ABdY 'digits/at' IMp")
opcion = agi.get_data('beep', timeout=6000, max_digits=1)
estado = {'1':'confirmada','2':'cancelada','3':'reprogramar'}.get(opcion)
if estado:
    cur.execute("UPDATE citas SET estado=%s WHERE id=%s",(estado,cita_id)); db.commit()
    agi.stream_file('demo-thanks')
    with open('/var/log/asterisk/citas.log','a') as f:
        f.write(f"{datetime.datetime.now()} | {paciente} | {estado}\n")
else:
    agi.stream_file('vm-goodbye')
agi.hangup()
```

## Resultado ✅
- Extensiones 1001/1002/1003 registran y se llaman entre sí.
- Marcar **100** → reproduce la cita, DTMF 1/2/3 actualiza la BD (`confirmada`/`cancelada`/`reprogramar`) y escribe `/var/log/asterisk/citas.log`.

---

# Componente 4 — Dockerización de la PBX

## `~/pbx-docker/docker-compose.yml`
```yaml
services:
  asterisk:
    image: andrius/asterisk:latest
    container_name: asterisk-pbx
    network_mode: host
    volumes:
      - ./config/pjsip.conf:/etc/asterisk/pjsip.conf
      - ./config/extensions.conf:/etc/asterisk/extensions.conf
    restart: unless-stopped
```
```bash
sudo systemctl stop asterisk      # liberar el puerto 5060
cd ~/pbx-docker && sudo docker compose up -d
sudo docker exec asterisk-pbx asterisk -rx "pjsip show endpoints"
```

## Resultado ✅
- Asterisk corriendo como contenedor `asterisk-pbx`.
- **Llamadas entre participantes** (1001 ↔ 1002) funcionando contra la PBX dockerizada.

---

# Componente 2 — Aseguramiento (SBC Kamailio)

## Instalación
```bash
sudo apt install -y kamailio kamailio-tls-modules rtpengine
```

## Certificados TLS
```bash
sudo mkdir -p /etc/kamailio/certs
sudo openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout /etc/kamailio/certs/kamailio.key \
  -out /etc/kamailio/certs/kamailio.crt \
  -days 365 -subj "/CN=18.209.87.24"
sudo chown root:kamailio /etc/kamailio/certs/*
sudo chmod 640 /etc/kamailio/certs/*
```

## `tls.cfg`
```ini
[server:default]
method = TLSv1.2+
private_key = /etc/kamailio/certs/kamailio.key
certificate = /etc/kamailio/certs/kamailio.crt
verify_certificate = no
require_certificate = no
[client:default]
verify_certificate = no
require_certificate = no
```

## rtpengine — `/etc/rtpengine/rtpengine.conf`
```ini
[rtpengine]
table = -1
interface = 172.31.5.193!18.209.87.24
listen-ng = 127.0.0.1:2223
port-min = 10000
port-max = 20000
log-level = 6
```

## Kamailio SBC — `/etc/kamailio/kamailio.cfg` (extracto)
```
enable_tls=yes
listen=udp:172.31.5.193:5060 advertise 18.209.87.24:5060
listen=tls:172.31.5.193:5061 advertise 18.209.87.24:5061

loadmodule "tls.so"
loadmodule "topoh.so"       ; ocultamiento de topología
loadmodule "rtpengine.so"   ; relay de media (SRTP)
loadmodule "nathelper.so"

modparam("tls", "config", "/etc/kamailio/tls.cfg")
modparam("topoh", "mask_ip", "18.209.87.24")
modparam("rtpengine", "rtpengine_sock", "udp:127.0.0.1:2223")

# Relay de señalización hacia la PBX + alias de contacto (NAT) + rtpengine
```

## Grupos de seguridad (AWS)
| VM | Regla | Puerto | Origen |
|---|---|---|---|
| **SBC** | SIP TLS | 5061 | 0.0.0.0/0 |
| **SBC** | RTP/SRTP | 10000-20000 UDP | 0.0.0.0/0 |
| **PBX** | SIP | 5060 | **solo SBC** |
| **PBX** | RTP | 10000-20000 UDP | **solo SBC** |
| Ambas | SSH | 22 | Mi IP |

## Verificación de seguridad
```bash
sudo ss -tlnp | grep 5061          # TLS activo
sudo systemctl status rtpengine-daemon
sudo sngrep                        # análisis de tráfico SIP
```

## Resultado
- ✅ SBC en VM independiente (Kamailio 6.0.5).
- ✅ **TLS** para señalización en el puerto 5061.
- ✅ **Ocultamiento de topología**: los registros llegan a Asterisk mostrando la IP del **SBC** (`172.31.5.193`), no la IP real del cliente.
- ✅ **Security Groups**: la PBX solo acepta tráfico desde el SBC (protegida de Internet). Se detectó y bloqueó un escáner `sipvicious`.
- ✅ **rtpengine** para relay de media (SRTP).

---

# Componente 3 — Agente Virtual Conversacional (n8n)

> Documentado en detalle en el repo **[lab-n8n-ia-slack-voz](https://github.com/Aburahamu20/lab-n8n-ia-slack-voz)** (Labs 3.2.2 y 3.3.2).

- **Slack:** flujo `Slack Trigger → AI Agent → Send a message`.
- **Voz (IVR IA):** `Webhook → AI Agent → Respond to Webhook` + agente de voz de **ElevenLabs** (TTS/STT).
- **Modelo:** OpenAI Chat Model + credencial **OpenRouter** + `google/gemini-2.5-flash` + Max Tokens 1000.

---

## 📌 Datos del proyecto
| Elemento | Valor |
|---|---|
| PBX (Asterisk) | 52.90.109.22 / 172.31.21.103 |
| SBC (Kamailio) | 18.209.87.24 / 172.31.5.193 |
| Extensiones SIP | 1001, 1002, 1003 |
| IVR de citas | extensión 100 |
| Puertos | SIP 5060/5061 (TLS) · RTP 10000-20000 |

## 🛑 Al finalizar
Detener las instancias EC2 para no consumir créditos. Al reiniciarlas, las IP públicas cambian.
