# DCC zDecoder

<!-- markdownlint-configure-file {"MD033": {"allowed_elements": ["br"]}} -->
<!-- markdownlint-disable-next-line MD033 MD045 -->
<img src="img/zdecoder.jpg" width="500">

- [DCC zDecoder](#dcc-zdecoder)
  - [Beschreibung](#beschreibung)
  - [Platinen](#platinen)
  - [Librarys](#librarys)
  - [PlatformIO](#platformio)
  - [Pin mapping](#pin-mapping)
  - [Betriebsarten](#betriebsarten)
    - [in Vorbereitung](#in-vorbereitung)
  - [Schema](#schema)
  - [Materialliste](#materialliste)
  - [Anschlüsse](#anschlüsse)
  - [Inbetriebnahme](#inbetriebnahme)
  - [Web UI](#web-ui)
    - [Overview](#overview)
    - [Groups](#groups)
    - [Config](#config)
  - [WiFi](#wifi)
    - [Default Password](#default-password)
    - [Default IP address](#default-ip-address)
    - [OTA](#ota)
    - [Configuration options](#configuration-options)
    - [Blinking codes](#blinking-codes)
  - [Firmware](#firmware)
  - [Reset](#reset)

## Beschreibung

Das ist ein NRMA DCC dekoder basirend auf einem ESP32 NodeMCU.

- Er kann bis zu 16 Ausgänge ansteuern.
- Stellt eine Wifi AP zur verfügung oder kann in Wifi Netz integriert werden
- Wird via Web UI konfiguriert
- Kann via DCC oder Web UI gesteuert werden

Die DCC-Adressen und Ausgangsgruppen werden über die Weboberfläche eingestellt. Die CV-Programmierung über DCC ist für dieses Projekt deaktiviert; ein ACK-Ausgang ist nicht erforderlich.

Der Decoder kann an einer Spannung von 8 - 28V DC oder 18 - 36V AC betrieben werden. Pro Ausgang
kann eine Last von 500mA geschaltet werden. Ist J1 auf der Stellung 5V, darf der gesamt Strom 1A
nicht übersteigen.

[Top of document](#dcc-zdecoder)

## Platinen

Unbestückte Platinen sind bei mir erhältlich für CHF 5.00 / Stück plus Porto. Bestückte Platinen CHF 30.00 plus Porto

[Top of document](#dcc-zdecoder)

## Librarys

Die Bibliotheken werden über die in [platformio.ini](platformio.ini) angegebenen lokalen Verzeichnisse eingebunden. Für den Build werden insbesondere benötigt:

| Bibliothek | Lokales Verzeichnis | Vorhandene Version |
| --- | --- | --- |
| [ESP32-DecoderCore](https://github.com/minou65/ESP32-DecoderCore) | `Libs/MoBa/ESP32-DecoderCore` | 1.0.10 |
| [NmraDcc](https://github.com/mrrwa/NmraDcc) | `Libs/MoBa/NmraDcc` | 2.0.17 |
| [IotWebConf](https://github.com/minou65/IotWebConf) | `Libs/Private/IotWebConf` | 3.5.2 |
| [IotWebConfAsync](https://github.com/minou65/IotWebConfAsync) | `Libs/Private/IotWebConfAsync` | 1.5.0 |
| [IotWebRoot](https://github.com/minou65/IotWebRoot) | `Libs/Private/IotWebRoot` | 1.1.2 |
| [ESP32Servo](https://github.com/madhephaestus/ESP32Servo) | `Libs/Private/ESP32Servo` | 3.2.0 |
| [AsyncTCP](https://github.com/ESP32Async/AsyncTCP) | `Libs/External/Async_TCP` | 3.4.1 |
| [ESPAsyncWebServer](https://github.com/ESP32Async/ESPAsyncWebServer) | `Libs/External/ESP_Async_WebServer` | 3.7.7 |

Die ESP32-Arduino-Bibliotheken wie WiFi, DNSServer und ArduinoOTA werden vom Framework bereitgestellt. Sound ist in [DecoderCoreConfig.h](src/DecoderCoreConfig.h) deaktiviert; `ESP32-audioI2S` wird deshalb in der PlatformIO-Konfiguration ausgeschlossen. Soll Sound aktiviert werden, muss auch dieser Ausschluss angepasst und eine kompatible Audio-Bibliothek verwendet werden.

[Top of document](#dcc-zdecoder)

## PlatformIO

Das Projekt verwendet die Umgebung `nodemcu-32s` für den ESP32 NodeMCU-32S mit Arduino-Framework. PlatformIO Core oder die PlatformIO-Erweiterung für Visual Studio Code installieren und das Projektverzeichnis öffnen.

Die konfigurierten Bibliothekspfade sind relativ zum Projektverzeichnis. Standardmässig wird folgende Struktur erwartet:

```text
repos/
├── MoBaProjekte/
│   └── zDecoder/
└── Libs/
    ├── External/
    ├── MoBa/
    └── Private/
```

Die oben aufgeführten Bibliotheken müssen in den jeweiligen Verzeichnissen vorhanden sein. Bei einer anderen Verzeichnisstruktur `lib_extra_dirs` in [platformio.ini](platformio.ini) anpassen.

Im Projektverzeichnis:

```sh
pio run -e nodemcu-32s
pio run -e nodemcu-32s -t upload
pio device monitor -e nodemcu-32s
```

Der serielle Monitor verwendet 115200 Baud. Die erzeugte Firmware liegt unter `.pio/build/nodemcu-32s/firmware.bin`. Bei einem erfolgreichen Build aktualisieren die Build-Skripte [version.h](src/version.h); ein fehlgeschlagener Build übernimmt die neue Versionsnummer nicht. Ist `PLATFORMIO_BIN_DIR` gesetzt, wird die Firmware zusätzlich als `nodemcu-32s_<Projektverzeichnis>.bin` dorthin kopiert. Ist die Variable nicht gesetzt, entfällt die Kopie.

[Top of document](#dcc-zdecoder)

## Pin mapping

In der Header datei [pinmapping.h](src/pinmapping.h) können die Pins für die 16 Ausgänge an die eigenen Bedürfnisse angepasst werden.

```cpp
static uint8_t ChannelToGPIOMapping[16] = {
    GPIO_NUM_23, // O11
    GPIO_NUM_22, // O12
    GPIO_NUM_21, // O13
    GPIO_NUM_19, // O14
    GPIO_NUM_18, // O15
    GPIO_NUM_17, // O16
    GPIO_NUM_16, // O17
    GPIO_NUM_4,  // O18

    GPIO_NUM_33, // O21
    GPIO_NUM_32, // O22
    GPIO_NUM_25, // O23
    GPIO_NUM_26, // O24
    GPIO_NUM_27, // O25
    GPIO_NUM_14, // O26
    GPIO_NUM_12, // O27
    GPIO_NUM_13  // O28

};
```

[Top of document](#dcc-zdecoder)

## Betriebsarten

Der zDecoder untersützt folgende Betriebsarten

- [Watchdog](doc/watchdog.md#watchdog-1)
- [einfacher Ausgang](doc/blinkers.md#einfacher-ausgang)
- [Blinker](doc/blinkers.md#blinker)
- [Wechselblinker](doc/blinkers.md#wechselblinker)
- [Fernseher](doc/blinkers.md#fernseher)
- [Schweisslicht](doc/blinkers.md#schweissen)
- [Feuer](doc/blinkers.md#feuer)
- [Blitzlicht](doc/blinkers.md#blitzlicht)
- [Lauflicht 1](doc/blinkers.md#lauflicht-1)
- [Lauflicht 2](doc/blinkers.md#lauflicht-2)
- [Lauflicht 3](doc/blinkers.md#lauflicht-3)
- [Lauflicht 4](doc/blinkers.md#lauflicht-4)
- [Hausbeleuchtung](doc/blinkers.md#hausbeleuchtung)
- [Neonlampen](doc/blinkers.md#neon-lampe)
- [Natriumlampen](doc/blinkers.md#natrium-lampe)
- [Entkuppler](doc/coils.md#entkuppler)
- [Weiche](doc/coils.md#weiche)
- [Servo](doc/servo.md#servo-1)

[Top of document](#dcc-zdecoder)

### in Vorbereitung

- SBB Hauptsignal 2 flammig
- SBB Hauptsignal 3 flammig
- SBB Hauptsignal 4 flammig
- SBB Hauptsignal 5 flammig
- SBB Zwergsignal
- Strassensignal

[Top of document](#dcc-zdecoder)

## Schema

Das vollständige [Schema als PDF](sch/DCC%20zDecoder.pdf) und das [PCB-Layout als PNG](sch/DCC%20zDecoder.png) sind im Verzeichnis `sch` verfügbar.

![PCB Board](img/pcb-board.png)

![Schema](img/schema.png)

## Materialliste

[Partliste](sch/partlist.txt)

[Top of document](#dcc-zdecoder)

## Anschlüsse

| Klemmenblock | Beschreibung |
| --- | --- |
| X1 - X2 | + Anschluss für Verbraucher 5/12-28VDc, je nach position von J1 |
| X3 - X4 | - Anschluss für Verbraucher |
| X5 | DCC signal |
| X6 | Anschluss versorgungspannung für Decoder und Verbraucher. 12 - 28VDC/AC |
| X7 - X12 | Anschluss für Servos |

[Top of document](#dcc-zdecoder)

## Inbetriebnahme

Nachdem alles zusammengebaut ist und alle Lötstellen sorgfältig überprüft wurden, kann das Program auf den ESP aufgespielt werden.
Lauflicht 2

[Top of document](#dcc-zdecoder)

## Web UI

Mittels des Web User interfaces kann der zDecoder einfach konfiguriert und bedient werden

### Overview

auf dieser Seite sind alle wichtigen Informationn zu zDecoder ersichtlich

![Overview](img/webui-overview.png)

[Top of document](#dcc-zdecoder)

### Groups

auf dieser Seite können die Gruppen ein und ausgescahltet werden. Wird über DCC geschaltet, ist auf dieser Seite auch der jeweilige Status ersichtlich. Rot ist ausgeschaltet, grün ist eingeschaltet

![Alt text](img/webui-groups.png)

[Top of document](#dcc-zdecoder)

### Config

auf dieser Seite können die Gruppen erstellt und konfiguriert werden. Die Bedeutung und Verwendung der Parameter ist beim jeweiligen Objekt unter [Betriebsarten](#betriebsarten) beschrieben.

![Alt text](img/webui-config.png)

[Top of document](#dcc-zdecoder)

## WiFi

### Default Password

Wenn nicht mit einem AP verbunden, ist das Standardpasswort 123456789

[Top of document](#dcc-zdecoder)

### Default IP address

Wenn nicht mit einem AP verbunden, ist die IP Adresse 192.168.4.1

[Top of document](#dcc-zdecoder)

### OTA

OTA ist aktiviert und kann verwenbdet werden. Damit ist es möglich, die Software des zDecoders zu updaten ohne unter die Anlage krichen zu müssen. Die IP Adresse ist entweder die Default IP address oder die vom AP zugewissene. Port ist Standart

[Top of document](#dcc-zdecoder)

### Configuration options

Nach dem ersten Start müssen einige Werte eingerichtet werden.

| Parameter | Beschreibung |
| --- | --- |
| Thing name | Name des Decoders. Es sollten keine Sonderzeichen und <br> Umlaute verwendet werden. Punkte und Leerzeichen sollten <br> ebenfalls nicht verwendet werden. |
| AP password | Dieses Passwort wird verwendet, wenn Sie später auf <br> das Gerät zugreifen möchten. Sie müssen ein Passwort <br> mit mindestens 8, höchstens 32 Zeichen verwenden. <br> Es steht Ihnen frei, beliebige Zeichen zu verwenden, <br> Es sollte ein Passwort mit mindestens 12 Zeichen Länge gewählt werden. |
| WiFi SSID | Name des WLan mit welchem das thing verwendet werden soll. |
| WiFi password | Das Passwort zum Netzwerk, mit welchem das Thing verbunden werden soll. |

[Top of document](#dcc-zdecoder)

### Blinking codes

In der nachfolgenden Tabelle fasst die verschiedenen Blinkcodes zusammen

| Code | Bedeutung |
| --- | --- |
| rasches blinken | meisten ein, unterbrochen durch kurze aus perioden. <br> Eigener AP ist aktiviert und sie können mit <br> dem Smartphone oder einem Computer eine<br> Verbindung zum Thing herstellen. |
| wechsel blinken | Das Thing versucht mit einem AP zu verbinden |
| langsames blinken | meistens aus mit kurzem blinken <br> Das Thing ist online und mit dem WLan verbunden |

[Top of document](#dcc-zdecoder)

## Firmware

Für jeden Git-Release wird die passende Firmwaredatei (`.bin`) als Release-Asset bereitgestellt. Die veröffentlichten Dateien sind auf der [GitHub-Releases-Seite](https://github.com/minou65/zDecoder/releases) zu finden. Für den zDecoder ist die zum ESP32 Node32s gehörende Binärdatei zu verwenden.

### Firmware aktualisieren

1. Die gewünschte `.bin`-Datei aus dem betreffenden Git-Release herunterladen.
2. Den Decoder einschalten und mit demselben WLAN verbinden. Alternativ mit dem WLAN des Decoders verbinden, wenn dieser seinen eigenen Access Point bereitstellt.
3. Die Weboberfläche des Decoders im Browser öffnen: `http://<IP-Adresse>/update`. Die IP-Adresse ist die Standardadresse `192.168.4.1`, wenn der Decoder als Access Point läuft, oder die vom WLAN-Router zugewiesene Adresse.
4. Die heruntergeladene `.bin`-Datei auswählen und den Upload starten.
5. Warten, bis der Upload abgeschlossen ist und der Decoder neu gestartet hat. Währenddessen weder die Stromversorgung noch die WLAN-Verbindung unterbrechen. Anschliessend die Weboberfläche erneut öffnen und die angezeigte Firmwareversion prüfen.

Das Git-Release dient als Download-Ort; die Firmware wird nicht automatisch aus Git heruntergeladen. Die Datei muss manuell über die Update-Seite hochgeladen werden.

## Reset

Wurde das Passwort vergessen oder funktioniert der Decoder nicht mehr kann durch schliessen des Jumpers Reset während dem booten, der Decoder auf die Werkseinstellungen zurückgesetzt werden.

[Top of document](#dcc-zdecoder)
