# TeXstudio einrichten

Mein Favorit unter den LaTeX-Editoren ist TeXstudio. Dafür gibt es hauptsächlich zwei Gründe:

1. TeXstudio ist für alle wichtigen Betriebssysteme Linux/Windows/Mac OS X verfügbar.
2. Neben einer Rechtschreibprüfung sind auch Thesaurus und eine Grammatikkorrektur integriert.

## TeXstudio unter Debian/Ubuntu einrichten

Hauptsächlich arbeite ich an einem Notebook mit Debian 8, weshalb ich dazu eine Anleitung für die Einrichtung von TeXstudio verfassen kann. Diese Anleitung sollte auch bei Ubuntu und den meisten anderen Debian basierten Linux-Distributionen (Linux-Mint) funktionieren.

### TeXstudio und LaTeX installieren

Im Terminal lassen sich alle notwendigen Pakete mit dem folgenden Befehl installieren. Alternativ kann man natürlich die Pakete einzeln im Paket-Manager der Wahl installieren.

```Bash
sudo apt-get install texstudio texstudio-doc texstudio-l10n texlive-full mythes-de hunspell-de-de-frami
```

* TeXstudio ist in drei Pakete unterteilt. Das erste enthält das eigentliche Programm, während die weiteren Pakete die Dokumentation und die Lokalisierung (auch ins Deutsche) enthalten.
* Debian nutzt die LaTeX-Distribution texlive. Ich installiere immer das Paket ``texlive-full``, das alle verfügbaren texlive-Pakete enthält. Alternativen sind ``texlive`` und ``texlive-base``.
* ``mythes-de`` ist ein Thesaurus für Deutsch. Die entsprechenden Dateien werden im Ordner ``/usr/share/mythes`` installiert.
* Debian enthält normalerweise kein deutsche Wörterbuch für Hunspell, weshalb dieses noch installiert werden muss. Ich habe mich für das erweiterte Wörterbuch von Frami (Franz Michael Baumann) entschieden.

LanguageTool ist nicht in den Paket-Quellen von Debian enthalten. Diese in Java geschriebene Grammatikkorrektur kann man von der Website https://www.languagetool.org/ herunterladen und in ein beliebiges Verzeichnis entpacken.

### TeXstudio einrichten

Nach dem ersten Start sollte man den Menü-Eintrag ``Optionen > TeXstudio konfigurieren...`` aufrufen. Die folgenden Abschnitte beschreiben die Tabs des TeXstudio konfigurieren Dialog.

**Hinweis:** Bei mir (Debian 8 mit Gnome3) wird der Dialog zu schmal angezeigt (ein horizontaler Scrollbalken ist sichtbar). Der Dialog lässt sich problemlos breiter ziehen, wodurch alle Bedienelemente sichtbar werden. 

#### Allgemein

Unter **Wörterbuch Verzeichnisse** sollte ``/usr/share/hunspell`` eingetragen sein. Eine Alternative ist ``/usr/share/myspell``, da Debian dort Links zu den hunspell-Wörterbüchern erzeugt. Bei der folgenden Auswahl **Standardsprache** sollten alle installierten Wörterbücher aufgeführt sein und somit auch **de_DE_frami**.

Die nächste Option trägt die Bezeichnung **Thesaurus Datenbank** und ist meist nicht vorgegeben. Dort wählt man die Datei ``th_de_DE_v2.dat`` aus, welche sich im Ordner ``/usr/share/mythes/`` befindet.

#### Befehle

In diesem Tab muss man nichts anpassen. LaTeX mit allen zugehörigen Programmen (pdflatex, bibtex usw.) wird im Ordner ``/usr/bin/`` installiert, in dem Linux automatisch nach ausführbaren Dateien sucht. Die vorgegebenen Befehle, wie z.B. ``pdflatex -synctex=1 -interaction=nonstopmode %.tex`` funktionieren deshalb ohne Pfadangabe.

#### Erzeugen

Den **Standardcompiler** kann man von **PdfLaTeX** auf **Latexmk** ändern. Das hat den Vorteil, dass das Kompilieren schneller durchläuft. **Latexmk** ist ein intelligenter Compiler, der nur mehrere Durchläufe ausführt, wenn dies notwendig ist.

Möchte man den integrierten **PDF Betrachter** nicht nutzen, dann stellt man die gleichnamige Option um. Der integrierte PDF Betrachter lässt sich auch in einem eigenen Fenster öffnen.

#### Tastenkürzel

In diesem Tab passe ich keine Optionen an.

#### Editor

In diesem Tab passe ich keine Optionen an.

#### Syntaxhervorhebung

In diesem Tab passe ich keine Optionen an.

#### Vervollständigung

Anfangs sind nur wenige Optionen bei **Nutze die folgenden Wortlisten** aktiv. Hier kann jeder die Pakete auswählen, die er häufig verwendet. Als Physiker wähle ich z.B. **amsmath**, **amssymb** und **units**. Außerdem verwende bei der Option **Bevorzugte Kommandos** die Auswahl **Meist genutzt** statt **Typisch**, um auf meine Nutzung angepasste Vorschläge zu erhalten.

#### Grammatik

LanguageTool aktiviert man, indem man bei **LT Pfad** die Datei ``languagetool-server.jar`` auswählt und die Option **Starte LanguageTool falls es nicht läuft** aktiviert. Hat man den LanguageToll-Server eh laufen, weil man ihn z.B. mit Firefox nutzt, dann muss man in diesem Tab nichts anpassen.

#### Vorschau

Die **Ausschnittvorschau** erspart einem das vollständige kompilieren des Dokuments, da beim Überfahren mit der Maus, eine Vorschau von Bildern und Formeln angezeigt wird. Die Option **Befehl** legt fest, auf welche Weise die Vorschau kompiliert wird. Die beste Erfahrung habe ich bisher mit **Vorschau mit dvipng --follow (parallel)** gemacht.

#### SVN

Ich nutze **git** als Versionsverwaltung, weshalb dieser Tab für mich nicht von Interesse ist.

#### Erweiterte Optionen

Aktiviert man die Checkbox **Erweiterte Optionen**, werden neue Tabs hinzugefügt und die bestehenden um zusätzliche Optionen ergänzt. Auf diese weiteren Optionen möchte ich nicht im Detail eingehen. Interessant finde ich dort die Optionen **Editor > Eingebundene Dateien automatisch laden** und **Erweiterter Editor > Zeilennummern anzeigen**.