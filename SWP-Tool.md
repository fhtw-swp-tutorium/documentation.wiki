Damit die automatisierte Überprüfung funktioniert, sind folgende Schritte notwendig:

###1. Patterns annotieren
Um die Abgabe überprüfen zu können, müssen Sie [folgendes __Nuget-Paket__](#) in Ihrem Projekt installieren. (_Hilfe [zur Installation](https://docs.nuget.org/consume/installing-nuget) von Nugetpaketen_).
Das installierte Nuget-Paket stellt ausschließlich **[Attribute](https://msdn.microsoft.com/de-at/library/z0w1kczw.aspx)** zur Verfügung, mit welchen Sie die von Ihnen implementierten Patterns annotiert müssen. 

Im Falle des Singleton Patterns würde das folgendermaßen aussehen: 

```c#
[Singleton]
public class TaskRepositorySingleton
{
    //Singleton implementation
}
```
Eine **genaue Beschreibung**, wie welche Patterns zu annotiert sind, finden Sie in den jeweiligen Übungen.


***



###2. SWP Tool ausführen
Das **SWP Tool** führt die automatisierte Überprüfung der implementierten Patterns durch. Es handelt sich um eine Konsolen Anwendung welche sowohl unter .NET als auch Mono lauffähig ist. 

####Verwendung:
1. Entpacken Sie die [aktuelle Version](#) des Tools lokal.
1. Starten sie die enthaltene `SwpTool.exe`.
1. Beim ersten Start werden Sie aufgefordert den Pfad zur kompilierten und ausführbaren Übung anzugeben. (_z.B.: `C:/temp/bin/Debug/Uebung1.exe`_) Danach müssen Sie eingeben, welche der Übung überprüft werden soll (_z.B.: `ue3`_)
1. Die Anwendung überprüft nun ob Patterns richtig implementiert wurden.

######Aufruf mithilfe von Parametern:
Sie können die Anwendung auch mithilfe von Parametern aufrufen: `SwpTool.exe pfadZurAnwendung -ue1|-ue2|-ue3`