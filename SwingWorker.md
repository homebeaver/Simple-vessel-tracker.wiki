<!--- ## SwingWorker --->

## Das EDT-Problem
Das Event-Dispatching-Thread Problem ist das Blockieren der GUI, wenn eine aufwendige Methode im [EDT](https://en.wikipedia.org/wiki/Event_dispatching_thread) ausgeführt wird. Dieses Problem ist nicht auf Java beschränkt, es tritt auch bei anderen GUI-Modellen auf.

## Swing Worker
Der separate `SwingWorker` Thread wird in einem Event-Listener gestartet, der im EDT ausgeführt wird. So wird der Event-Dispatching-Thread nicht blockiert.

Ein einfaches Beispiel [SwingWorker mit Callback](https://www.torsten-horn.de/techdocs/java-swing.htm) stammt von Torsten Horn.