
## Reflexion

### 1. Das "Works on my machine" Problem:
Normalerweise läuft eine Anwendung vielleicht nur auf meinem PC, weil dort bestimmte Versionen von Programmen installiert sind.  
Mit Docker habe ich eine isolierte Umgebung, die immer gleich funktioniert, egal auf welchem Rechner oder Betriebssystem der Container läuft.

### 2. Blaupause für die Infrastruktur:
Das Dockerfile ist wie ein Rezept: Es beschreibt exakt, wie die Umgebung aufgebaut wird.  
Man spricht deshalb von "Infrastructure as Code", weil die Infrastruktur nicht manuell eingerichtet wird, sondern reproduzierbar als Code definiert ist, also fertig out of the Box.

### 3. Trennung von Code und Abhängigkeiten:
Bei Node.js und Python ändern sich Abhängigkeiten oft (z.B. andere Versionen).  
Wenn ich eine lokale virtuelle Umgebung ins Image kopieren würde, wäre das Image unnötig groß und eventuell nicht mehr aktuell.  
Besser ist es wenn ich im Dockerfile definire (z.B. mit  "npm oder pip install requirements.txt), welche Abhängigkeiten installiert werden sollen.  
So ist das Image leichter, sauberer und die Abhängigkeiten sind reproduzierbar.

### 4. Ports
- EXPOSE im Dockerfile: Dokumentiert, auf welchem Port die Anwendung im Container lauscht (z.B. 80 bei Nginx).  
- docker run -p: Legt fest, wie dieser Port nach außen weitergeleitet wird. Beispiel: `-p 8080:80` bedeutet: außen Host Port 8080, innen Container Port 80.  
So kann ich frei wählen, wie der Container nach außen erreichbar ist, ohne den Container selbst ändern zu müssen.
