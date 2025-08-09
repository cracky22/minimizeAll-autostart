# Arduino HID-Tastaturemulation – Analyse

> **Hinweis:**  
> Dieser Code ist ein Beispiel für ein HID-Keyboard-Skript, das automatisierte Tastatureingaben auf einem verbundenen Rechner ausführt.  
> Die gezeigte Version enthält Funktionen, die in realen Szenarien missbraucht werden können (z. B. Download von Dateien in den Autostart-Ordner).  
> **Nicht auf fremden Systemen oder ohne ausdrückliche Erlaubnis ausführen!**  
> Zweck dieser README ist ausschließlich die technische Analyse.

## Zweck des Codes

Der Sketch nutzt die `Keyboard.h`-Bibliothek, um den Arduino (z. B. Leonardo, Micro) als USB-Tastatur zu verwenden.  
Nach dem Start führt das Skript eine Abfolge von Tasteneingaben und Kommandos in einer Windows-Eingabeaufforderung aus.

## Ablaufübersicht

1. **Sicherheits-Check beim Start**  
   - Pin 3 wird mit Pull-Up als Eingang gesetzt.  
   - Wenn der Pin beim Start **LOW** ist, wird das Programm in einer Endlosschleife angehalten (Hardware-Sperre).

2. **Initialisierung der Keyboard-Emulation**  
   - `Keyboard.begin()` startet die Tastaturemulation.  
   - Kurze Wartezeit (800 ms), um das Zielsystem reagieren zu lassen.

3. **Öffnen des Windows-"Ausführen"-Dialogs**  
   - `Win + R` wird gedrückt.  
   - Der Befehl `cmd` wird eingegeben und mit Enter bestätigt.

4. **Konfiguration der Eingabeaufforderung**  
   - Setzen von Titel, Fenstergröße und Prompt.  
   - Mehrere `Keyboard.print()` und `typeKey()` Aufrufe.

5. **Navigation zum Autostart-Ordner**  
   - Mit `cd`-Befehlen und Zeichen für Verzeichnistrenner (`\`) werden Systempfade manuell eingetippt.

6. **Herunterladen einer Datei per `curl`**  
   - URL wird Zeichen für Zeichen eingegeben.  
   - Die Datei wird im Autostart-Ordner gespeichert.

7. **Beenden der Eingabeaufforderung**  
   - `exit` wird eingegeben und bestätigt.

## Technische Details

- **Bibliothek:** `Keyboard.h`  
- **Hardware:** Arduino-kompatible Boards mit ATmega32U4 (Leonardo, Micro), die HID unterstützen  
- **Pin 3:** Start/Stop-Schalter (Pull-Up, GND für LOW)  
- **Funktionen:**  
  - `typeKey(int key)`: Simuliert einen einzelnen Tastendruck.  
  - `loop()`: Unbenutzt, da der Ablauf einmalig im `setup()` stattfindet.

## Sicherheitshinweis

Dieses Skript enthält potentiell schädliche Aktionen, wie das automatisierte Herunterladen und Platzieren von Dateien im Autostart eines Systems.  
Es ist **nicht** für produktiven oder unautorisierten Einsatz bestimmt.  
Nutze den Code ausschließlich in einer isolierten Testumgebung, um die Funktionsweise von HID-Keyboard-Skripten zu verstehen.

---

**Lizenz:** Analyse- und Lernzwecke, kein praktischer Einsatz auf Produktivsystemen.
