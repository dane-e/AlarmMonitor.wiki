# [DE] Datenbank - AlarmMonitor.sqlite
### Diese SQLITE Datenbank liefert zum Einen die Daten zu den Alarmen (Alarmadressen und Stichwortauflösungen), zum Anderen beinhaltet sie auch die Informationen der Benutzer für die Push-Benachrichtung per App.
Dabei besteht die Datenbank aus folgenden Tabellen:
- **[Alarme](https://github.com/dane-e/AlarmMonitor/wiki/Tabelle-Alarme)**: Alarmadresse mit Bezeichnung und Namen der Unteradressen.
- **[Stichworte](https://github.com/dane-e/AlarmMonitor/wiki/Tabelle-Stichworte)**: Wenn in Meldung Angabe von Indikationscodes, hiermit aufschlüsseln.
- **[UserAlarm](https://github.com/dane-e/AlarmMonitor/wiki/Tabelle-UserAlarm)**: Verknüpft Benutzer und Alarme => PUSH Benachrichtigung an App.
- **[Users](https://github.com/dane-e/AlarmMonitor/wiki/Tabelle-Users)**: Benutzerliste mit Infos wie eMail und Handynummer für Benachrichtigungen.