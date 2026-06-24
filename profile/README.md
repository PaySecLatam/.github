<!-- HEADER -->
<div align="center">

```
██████╗  █████╗ ██╗   ██╗███████╗███████╗ ██████╗
██╔══██╗██╔══██╗╚██╗ ██╔╝██╔════╝██╔════╝██╔════╝
██████╔╝███████║ ╚████╔╝ ███████╗█████╗  ██║
██╔═══╝ ██╔══██║  ╚██╔╝  ╚════██║██╔══╝  ██║
██║     ██║  ██║   ██║   ███████║███████╗╚██████╗
╚═╝     ╚═╝  ╚═╝   ╚═╝   ╚══════╝╚══════╝ ╚═════╝
 ██╗      █████╗ ████████╗ █████╗ ███╗   ███╗
 ██║     ██╔══██╗╚══██╔══╝██╔══██╗████╗ ████║
 ██║     ███████║   ██║   ███████║██╔████╔██║
 ██║     ██╔══██║   ██║   ██╔══██║██║╚██╔╝██║
 ███████╗██║  ██║   ██║   ██║  ██║██║ ╚═╝ ██║
 ╚══════╝╚═╝  ╚═╝   ╚═╝   ╚═╝  ╚═╝╚═╝     ╚═╝
```

**Hacking de Sistemas de Pago · Investigación · Latinoamérica**

[![Website](https://img.shields.io/badge/🌐_Web-lamechedelospayments.org-blueviolet?style=for-the-badge)](https://lamechedelospayments.org/)
[![Latam Village](https://img.shields.io/badge/🏕️_Village-Latam-red?style=for-the-badge)](#eventos)
[![X](https://img.shields.io/badge/Twitter-@PaySecLatam-1DA1F2?style=for-the-badge&logo=twitter)](https://twitter.com/PaySecLatam)
[![License](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey?style=for-the-badge)](LICENSE)

</div>

---

## 💳 ¿Qué es PaySec Latam?

**PaySec Latam** es una villa temática orientada a la **investigación y análisis de vulnerabilidades en sistemas de pago**. Nuestra misión es llevar la seguridad ofensiva y defensiva de infraestructuras de pago al corazón de las conferencias de hacking de habla hispana y latinoamericana.

Investigamos, rompemos y (re)construimos la seguridad de:

- 💳 Terminales POS y protocolos de pago (EMV, ISO 8583, APDU)
- 🏧 Cajeros automáticos (ATM) — lógica, red, y hardware
- 📡 Tecnología NFC / RFID en pagos contactless
- 🔌 Pasarelas de pago y APIs financieras
- 🏦 Infraestructuras bancarias y fintech de LATAM

> _"Si puedes comprar con él, probablemente podemos hackearlo."_

---

## 🗺️ Sobre la Villa

La villa de PaySec Latam es un espacio físico presente en eventos de seguridad donde hablamos sobre:

| Elemento | Descripción |
|---|---|
| 🏧 **ATM de demostración** | Cajero automáticos para práctica de pentesting físico y lógico |
| 📡 **Estación NFC/RFID** | Lectores, tarjetas clonables y demos de ataques relay |
| 💻 **Lab de Reversing** | Equipos con firmware de POS para análisis y RE |
| 🎯 **CTF de Pagos** | Challenges basados en escenarios reales de ataques financiero |
| 📚 **Talks & Workshops** | Charlas técnicas de investigadores de la región |
| 🛠️ **Hacking Toolbox** | Mesa con hardware y herramientas para interactuar en vivo |

---

## 📅 Eventos

### Próximos

| Evento | Fecha | Lugar | Estado |
|---|---|---|---|
| 🔴 Pwn3dCon | Septiembre 2026 | Guatemala, GT | `Confirmado` |
| 🟡 Por anunciar | TBD | LATAM | `En gestión` |

### Historial

| Evento | Año | Lugar |
|---|---|---|
| Pwn3dCon #2 | 2025 | Guatemala, GT |
| Bugcon | 2025 | Ciudad de México, MX |
| Tropicon | 2025 | Cozumel, MX |

---

## 🔬 Áreas de Investigación

### 💳 EMV & Chip
Análisis del estándar EMV (Europay, Mastercard, Visa) — desde la comunicación APDU entre tarjeta y terminal hasta vulnerabilidades en la implementación de los kernels de contactless.

### 🏧 ATM Security
Evaluación de cajeros automáticos: desde ataques de black-box y jackpotting hasta análisis de red del protocolo XFS/NDC/DDC.

### 📡 NFC & Contactless
Investigación en pagos por aproximación: clonación, ataques relay, fuzzing de APDUs y análisis de tokens de pago.

### 🔌 APIs & Gateways
Revisión de seguridad en pasarelas de pago, autenticación OAuth en fintechs, y lógica de negocio en endpoints de cobro.

### 🏦 Fraude & OSINT Financiero
Técnicas de análisis de fraude, ingeniería social aplicada a entornos bancarios y recolección de inteligencia financiera abierta.

---

## 🛠️Repositorios

> ⚠️ Todo el material de este repositorio es con fines educativos y de investigación ética. Úsalo responsablemente.

### Software & Scripts
| Repositorio | Descripción | Lenguaje |
|---|---|---|
| `[paysec-atm-lab]` | Entorno de laboratorio para práctica con ATMs | Python |
| `[emv-fuzzer]` | Fuzzer para comandos APDU en terminales EMV | Python |
| `[nfc-relay-demo]` | Demo educativa de ataque relay NFC | C / Python |
| `[pos-pcap-parser]` | Parser de capturas de tráfico POS (ISO 8583) | Python |
| `[ctf-payment-challenges]` | Challenges CTF temáticos de pagos | Multi |

> 📌 Los repositorios marcados con `[ ]` son los que próximamente publicaremos. ¡Síguenos para no perdértelos!

---

## 📖 Recursos

### Estándares
- [EMVCo — emvco.com](https://www.emvco.com/) — Especificaciones oficiales EMV
- [PCI DSS](https://www.pcisecuritystandards.org/) — Estándar de seguridad de datos para pagos
- [ISO 8583](https://en.wikipedia.org/wiki/ISO_8583) — Protocolo de mensajería financiera

---

## 🤝 Cómo Participar

### En la villa (presencial)
1. Preséntate en nuestro espacio durante el evento
2. Trae tu laptop y curiosidad
3. Participa en el CTF o los workshops
4. Comparte tus ideas con la comunidad
---

## 💜 Sponsors & Supporters

Personas y organizaciones que hacen posible esta villa.

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/electroniccats">
        <img src="https://github.com/electroniccats.png" width="80px" style="border-radius:50%;" alt="electroniccats"/><br/>
        <sub><b>ElectronicCats</b></sub><br/>
        <sub>@electroniccats</sub>
      </a>
      <br/><sub>🥈Community</sub>
    </td>
    <td align="center">
      <a href="https://github.com/pwnlabmx">
        <img src="https://github.com/pwnlabmx.png" width="80px" style="border-radius:50%;" alt="pwnlabmx"/><br/>
        <sub><b>Pwnlabmx</b></sub><br/>
        <sub>@pwnlabmx</sub>
      </a>
      <br/><sub>🥈Community</sub>
    </td>
    <td align="center">
      <a href="https://github.com/!sOak">
        <img src="https://github.com/X.png" width="80px" style="border-radius:50%;" alt="!sOak"/><br/>
        <sub><b>!sOak</b></sub><br/>
        <sub>@!sOak</sub>
      </a>
      <br/><sub>🥇GOLD</sub>
    </td>
    <td align="center">
      <a href="(https://www.linkedin.com/in/stuxnet/)">
        <img src="https://via.placeholder.com/80/cccccc/ffffff?text=%3F" width="80px" style="border-radius:50%;" alt="Sé el próximo"/><br/>
        <sub><b>¿Tu nombre aquí?</b></sub><br/>
        <sub>Contáctanos</sub>
      </a>
      <br/><sub>➕ Únete</sub>
    </td>
  </tr>
</table>

---

## ⚖️ Ética & Responsabilidad

PaySec Latam opera bajo los principios del **hacking ético**:

- ✅ Toda investigación se realiza en entornos controlados con autorización
- ✅ Los hallazgos se reportan responsablemente (responsible disclosure)
- ✅ El material educativo no debe usarse para actividades ilegales
- ❌ No apoyamos ni promovemos el fraude financiero ni actividades ilícitas
- ❌ No publicamos exploits activos contra sistemas en producción sin coordinación con el proveedor

Consulta nuestro [Código de Conducta](CODE_OF_CONDUCT.md) para más información.

---

## 📡 Síguenos

<div align="center">

[![Website](https://img.shields.io/badge/🌐_lamechedelospayments.org-Visit-blueviolet?style=flat-square)](https://lamechedelospayments.org/)
[![Twitter](https://img.shields.io/badge/Twitter-Follow-1DA1F2?style=flat-square&logo=twitter)](https://twitter.com/PaySecLatam)
[![GitHub](https://img.shields.io/badge/GitHub-Star_⭐-181717?style=flat-square&logo=github)](https://github.com/PaySecLatam)

_Hecho con ❤️ desde Latinoamérica · Investigación responsable en sistemas de pago_

</div>

---

<div align="center">
<sub>PaySec Latam · <a href="https://lamechedelospayments.org">lamechedelospayments.org</a> · CC BY-SA 4.0</sub>
</div>
