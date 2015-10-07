# Installation

Damit der Connector funktioniert, müssen noch einige Dinge auf ihrem Computer installiert werden.
Dies geschieht größtenteils automatisch, ist jedoch nicht aus Kommodo oder NotePad++ heraus möglich.
Daher wird im folgenden Schrittweise erklärt, was Sie unter verschiedenen Betriebssystemen tun müssen:

## Installation unter Windows

1. Laden Sie sich den sqlite_connector herunter und speichern Sie ihn in ihrem Downloadverzeichnis.
   * ![Download-Verzeichnis unter Windows (7)](https://gitlab.com/Stex/edu.sqlite_connector/uploads/25dd63e94c477eebd5f1af7e788f2937/windows_download.png "Download-Verzeichnis unter Windows")
2. Öffnen Sie nun ein neues `Ausführen`-Fenster. 
   Drücken Sie hierzu `WINDOWS + R` (oder, wenn das nicht funktioniert `WINDOWS + SHIFT + R`)
   * ![Ausführen-Fenster](https://gitlab.com/Stex/edu.sqlite_connector/uploads/416c3df913051c6f7503e9a82e242e65/windows_run.png "Ausführen-Fenster")
3. Geben Sie in dem Textfeld `cmd` ein und klicken Sie auf `OK`
4. Nun sollte ein neues schwarzes Fenster aufgegangen sein:
   * ![CMD-Fenster](https://gitlab.com/Stex/edu.sqlite_connector/uploads/f13a2a54e6b3d17b1d7360457039d618/windows_cmd.png "CMD-Fenster")
5. Geben Sie nun folgende Zeile ein und drücken Sie anschließend die `Enter`-Taste:
    `ruby %USERPROFILE%\Downloads\sqlite_connector.rb`
6. Das Programm wird Sie nun u.U. fragen, ob Sie eine unsichere Quelle hinzufügen möchten.
   Geben Sie an dieser Stelle `y` (bzw. `j`, abhängig von Ihrer Ausgabe) ein und bestätigen Sie mit der `Enter`-Taste
   * ![Unsichere Quelle hinzufügen](https://gitlab.com/Stex/edu.sqlite_connector/uploads/c4a55b2328da101c61f353f5e90bd369/windows_insecure_source.png "Unsichere Quelle hinzufügen")
7. Nun kann es ein kleines Bisschen dauern. Bitte schließen Sie das Fenster nicht, auch wenn eine Zeit lang keine Ausgabe mehr auf der Bildschirm erscheint.

Am Ende sollte entweder ein grüner Text erscheinen, der Ihnen mitteilt, dass die Installation erfolgreich war
oder eine rote Fehlermeldung. Sollte letzteres der Fall sein, melden Sie sich bitte bei ihrem Übungsgruppenleiter.
   
![Erfolgreiche Installiation](https://gitlab.com/Stex/edu.sqlite_connector/uploads/e7dba5a56bc14d4ec29dcd0b11dfec52/windows_success.png "Erfolgreiche Installation unter Windows")

## Installation unter Linux

1. Laden Sie sich den sqlite_connector von der Veranstaltungsseite herunter und speichern Sie ihn in ihrem Downloadverzeichnis (`/home/NUTZERNAME/Downloads`)
   * ![Linux Downloads](https://gitlab.com/Stex/edu.sqlite_connector/uploads/7024d766bc083f2e589e00a8146f9b47/linux_downloads.png "Downloadverzeichnis")
2. Öffnen Sie neues Terminal, indem sie entweder `STRG + ALT + T` drücken oder "Terminal" im Anwendungsmenü auswählen
   * ![Terminalfenster](https://gitlab.com/Stex/edu.sqlite_connector/uploads/6f19ecc3af0307679d3acae4aaa88974/linux_terminal.png "Terminalfenster")
3. Führen Sie folgende Zeile in Ihrem Terminal aus:
   `ruby ~/Downloads/sqlite_connector.rb`
   * ![Ausführen des Kommandos](https://gitlab.com/Stex/edu.sqlite_connector/uploads/e22336a55bbce522a81a8bb627b4aa1e/linux_command.png "Ausführen der Installation")

4. Das Programm wird nun versuchen, die notwendigen Abhängigkeiten zu installieren.
   Dabei kann es passieren, dass Sie nach Ihrem Passwort gefragt werden, welches zur Installation
   benötigt wird. Bitte folgen Sie anschließend den Anweisungen auf dem Bildschirm, ggf. müssen Sie noch einmal mit `Y` bzw. `J` bestätigen (je nach Sprache)
   * ![Passwortanfrage](https://gitlab.com/Stex/edu.sqlite_connector/uploads/68f186b9e287d21023160ff6988fc6bd/linux_sudo.png "Passwortanfrage")
   * ![Bestätigung](https://gitlab.com/Stex/edu.sqlite_connector/uploads/c47d07bfe88410fc97c61ae7e79372dd/linux_sudo_2.png "Bestätigen der Installation")

Am Ende sollte entweder ein grüner Text erscheinen, der Ihnen mitteilt, dass die Installation erfolgreich war
oder eine rote Fehlermeldung. Sollte letzteres der Fall sein, melden Sie sich bitte bei ihrem Übungsgruppenleiter.

![Erfolg!](https://gitlab.com/Stex/edu.sqlite_connector/uploads/adb77a917221e2af74bea2d2ca8fdf23/linux_success.png "Erfolgsmeldung unter Linux")

## Installation unter OSX

Hier sollte eigentlich alles schon vorhanden sein.
Sollte bei der Benutzung eine Fehlermeldung a la "Bitte melden Sie sich bei Ihrem Übungsgruppenleiter" erscheinen, so tun Sie dies bitte.