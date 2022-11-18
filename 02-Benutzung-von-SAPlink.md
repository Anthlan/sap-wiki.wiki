Bei SAPlink handelt es sich um eine Eintwicklung von [sapmentors](https://github.com/sapmentors) die bis 2019 durchgeführt wurde. Dieses Projekt war der Vorgänger zu [abapGit](https://github.com/abapGit/abapGit). (Offtopic die [Danksagung](https://blogs.sap.com/2017/06/22/saplink-thankyou/) )
Wenn du lieber mehr abapGit wissen möchtest, dann -> _addlink_

# Wofür kannst du es benutzen?

SAPLINK ist eine tolle Lösung für Quellcode und andere Entwicklungsobjekte für verschiedene Anwendungsfälle: 
1.  Entwicklungen zwischen zwei SAP System austauschen, die nicht über eine Transportschiene verbunden sind
2.  Eigene Entwicklungen abspeichern
3.  Einfaches Renaming bzw. Refactoring von Quellcode
Das Tool kann bei der initialen bzw. abschließenden Arbeit sehr unterschützend wirken und besonders für externe Dienstleister einen Mehrwert bringen.

Die Source Datein sind auf dem Git zu [SAPlink](https://github.com/sapmentors/SAPlink) vorhanden.

# Wie kannst du es benutzen?

Im Endeffekt ist es ganz einfach. Du musst lediglich den Quellcode der aktuellen Installer Datei [SAPlink Installer](https://github.com/sapmentors/SAPlink/blob/master/build/zsaplink_installer.txt) kopieren und in deinem SAP System in einen neuen Report rein kopieren. Der Report sollte optimalerweise wie der Originalreport heißen, ansonsten muss entsprechend die REPORT Zeile angepasst werden. (Beispiel Zeile 19)
![grafik](https://user-images.githubusercontent.com/117460898/201857551-6aa0d7a2-94d5-4015-aceb-1f2d91e45cfd.png)

Demo für Aldo
