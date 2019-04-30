[[cpp-semster]]
= Semesterübersicht {cpp} 2019
:book-title: {doctitle}
:author: Prof. Dr. Frank Grimm
//:email:
//:revnumber: 1.0, März 2019
:revdate: {docdate}
:revyear: 2019
:subject:
:keywords:
:doctype: book
:media: screen
:icons: font
:lang: de
:doctype: book
:backend: html5
:docinfo:
:source-highlighter: coderay
:coderay-linenums-mode: table
//:numbered:
:chapter-label:
:experimental:
:toc:
:toclevels: 2
:toc-title: Inhaltsverzeichnis

== 8.3.

* Hello-World in CLion
* Hello-World in Jupyter
* Ergänzungen:
** link:https://www.youtube.com/watch?v=zMrP8heIz3g[{cpp} Weekly - Ep 101 - Learning "Modern" {cpp} - 1: The Tools]
** link:https://www.youtube.com/watch?v=juJaaCf_yKc&t=240s[{cpp} Weekly - Ep 102 - Learning "Modern C++" - 2: Hello World]

== 13.3.

* link:../wiki/Arkanoid[Einstieg Arkanoid]
** **Notwendige Vorarbeiten**:
*** Mit dem Sourcecode von Arkanoid, Version 1-4 vertraut machen; der Sourcecode ist im CLion-Projekt `arkanoid2019` (`/home/user/CLionProjects`) zu finden.
* Themen:
** link:Arkanoid[Einstieg Arkanoid (Version 1, 2, 3)]
* Ergänzungen:
** zu `constexpr`:
*** link:https://www.heise.de/developer/artikel/C-Core-Guidelines-Programmierung-zur-Compilezeit-mit-constexpr-4296535.html[Rainer Grimm: {cpp} Core Guidelines: Programmierung zur Compilezeit mit constexpr]
*** link:https://www.youtube.com/watch?v=UYEyHlynkPc[{cpp} Weekly - Ep 104 - Learning "Modern" C++ - 4 : const and constexpr]
*** link:https://www.youtube.com/watch?v=PJwd4JLYJJY[CppCon 2017: Ben Deane & Jason Turner “constexpr ALL the Things!”]
*** link:https://www.youtube.com/watch?v=hErD6WGqPlA[{cpp} Weekly - Ep 13 Fibonacci: You're Doing It Wrong]
*** link:https://www.youtube.com/watch?v=3SXML1-Ty5U[{cpp} Weekly - Ep 45 - Compile Time Maze Generator (and Solver)]
** allgemein zu Compiler-Optimierungen:
*** link:https://www.youtube.com/watch?v=yRKRqzekLU4[{cpp} Weekly - Ep 57 - Dissecting An Optimization]
*** link:https://www.youtube.com/watch?v=bSkpMdDe4g4[CppCon 2017: Matt Godbolt “What Has My Compiler Done for Me Lately? Unbolting the Compiler's Lid”]
*** link:https://www.youtube.com/watch?v=nAbCKa0FzjQ[C++Now 2018: Matt Godbolt “What Else Has My Compiler Done For Me Lately?”]
*** link:https://speice.io/2019/02/compiler-optimizations.html[]
*** link:https://kristerw.blogspot.com/2019/04/how-llvm-optimizes-geometric-sums.html[How LLVW optimizes geometric sums]
* Ergänzungen
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.001[main, Aufbau]: Abschnitt 1.4
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.001[Datentypen]: Abschnitt 1.6.2/3/4/7
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.001[Sichtbarkeit]: Abschnitt 1.7
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.002[Fuktionen]: Abschnitt 2.2
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.003[Klassen]: Abschnitt 3.3.1/2/3

== 15.3.
* **Notwendige Vorarbeiten**:
** siehe link:Aufgaben#1-termine[Aufgaben zum 15.3.]
** Arkanoid, Version 4: `Ball`-Getter und `Ball::update`
* Themen:
** link:https://github.com/whzcpp2019/primzahlen[Primzahlenaufgabe]
*** Konzepte:
**** Tests mit Catch2
**** `nodiscard`-Annotation
**** `const`-Funktionsargumente
**** vorzeichenlose und -behaftete Integer (`unsigned int`), Daseinsgrund und Probleme
***** ausführbares Beispiel zur Beschreibung des Problems: https://coliru.stacked-crooked.com/a/7fc06f898c129e8e
***** Siehe auch link:https://www.youtube.com/watch?v=PPAlh_FmO4M[C++ Weekly SE - Why -0xFFFFFFFF == 1]
** link:Arkanoid[Aufgaben zu Arkanoid, Version 4, 5, 6]
* Ergänzungen:
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.035[nodiscard]: Anhang A5
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.021[uint vs int]: Abschnitt 21.2.4

== 20.3.

* Themen:
** ergänzendes Beispiel zu Compiler-Optimierung durch `const`: https://godbolt.org/z/DPpam4
*** Wird `const int` verwendet, fällt `add` weg; Compiler addiert 42 und 23 direkt und lädt diesen Wert in Register für Variable 'c'
**** tut Compiler automatisch (ohne `const`), auch wenn Optimierungsgrad nicht (`O0`, also keine/nur minimale Optimierungen) ist
** ergänzendes Beispiel zu Berechnungen zur Compile-Zeit durch `constexpr`: https://godbolt.org/z/Km3aXL
*** Compiler berechnet Ergebnis von `fakultaet(10)` zur Compiler-Zeit
** Arkanoid: Referenzen, Abbildung von Objekten im Speicher, Variablen auf dem Call-Stack und deren Lebenszeit
*** Implementieren der TODOs in Arkanoid, Version 7
**** link:Arkanoid#arkanoid-version-7-kollisionserkennung-aber-richtig[Funktionierende Kollisionserkennung durch Referenzen]
* Ergänzungen:
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.004[shallow copy vs deep copy]: Seite 238
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.008[Call-Stack vs Heap]: Abschnitt 8.7.1
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.001[Referenzen]: Abschnitt 1.6.7

== 22.3.

* Praktikum:
** link:Trennung-Schnittstelle-und-Implementierung[Trennung Header und Implementierung]
*** Splitten Sie das link:https://github.com/whzcpp2019/primzahlen[Primzahlenprojekt] in einen Schnittstelle (`include/primzahlen.h`) und eine Implementierung (`src/primzahlen.cpp`)
**** die Tests soll in einer `main_tests.cpp`-Datei im Verzeichnis `tests` realisiert werden
**** erstellen sie zusätzlich eine `main.cpp`-Datei im Wurzelverzeichnis, in der Sie eine normale `main`-Methode implementieren, die die Funktionen aus `primzahlen.h` nutzt.
**** Grundkonzepte zum Kompilieren und Linken in C++
***** Jede C++-Datei ist Compilation-Unit und wird separat kompiliert (Resultat: Objektdatei, `.o`-Datei)
***** Objektdateien und Bibliotheken (Sammlung von Objektdateien) werden anschließend zu ausführbarer Datei zusammengelinkt
* Hintergrundinformationen zu Typ-Konvertierungen:
** https://www.modernescpp.com/index.php/c-insights-conversions
* Ergänzungen:
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.002[Header]: Abschnitt 2.3.2/2.9

== 27.3.

* Vorarbeiten
** https://github.com/whzcpp2019/komplexezahlen
** Lesen: A Tour of C++
*** Teil 1, bis einschließlich Abschnitt 2.2.4: https://isocpp.org/images/uploads/2-Tour-Basics.pdf
*** Teil 3: https://isocpp.org/files/papers/4-Tour-Algo-draft.pdf
**** Absch. 4.1, Absch. 4.3.1 und Absch. 4.4 bis einschließlich 4.4.1
* Feedback Lernfortschritt
** Tweedback-URL: https://tweedback.de/kuh2/quiz
*** Antwortmöglichkeiten:
**** A: Ich habe keine Probleme, dem Kursinhalt zu folgen; im Gegenteil, ich fühle mich unterfordert
**** B: Ich habe keine Probleme, dem Kursinhalt zu folgen; im Gegenteil, ich fühle mich aber nicht unterfordert oder überfordert
**** C: Ich habe einige Probleme, dem Kursinhalt zu folgen
**** D: Ich habe große Probleme, dem Kursinhalt zu folgen
* Erinnerung Prüfungsvorleistung 1
** https://classroom.github.com/a/dp9eys96
* Arkanoid: link:Arkanoid#arkanoid-version-8-bricks[Version 8: Bricks]
* Ergänzungen:
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.001[std::vector]: Abschnitt 1.9.3
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.001[auto]: Abschnitt 1.9.6

== 29.3.

* Erinnerung Prüfungsvorleistung 1
** https://classroom.github.com/a/dp9eys96
* Übung zu Kopierkonstruktor und Zuweisungsoperator
** link:Objektkopien[]
* link:Arkanoid#arkanoid-version-9[Arkanoid, Version 9: Erkennung von Kollisionen zwischen `Brick` und `Ball`]
* Ergänzungen:
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.027[erase()]: Abschnitt 27.3
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.023[remove_if()]: Abschnitt 23.11.9
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.012[Lambda]: Kapitel 12
** Objektkopien:
*** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.008[Zuweisungsoperator]: Abschnitt 8.2.2
*** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.003[Kopierkonstruktor]: Abschnitt 3.3.4

== 3.4.
* Arkanoid
** link:https://github.com/whzcpp2019/cpp/wiki/Arkanoid#arkanoid-version-10-vererbung[Arkanoid, Version 10: Vererbung]
** link:https://github.com/whzcpp2019/cpp/wiki/Arkanoid#arkanoid-version-11-funktions-templates[Version 11: Funktions-Templates für `isIntersecting()`]
*** Prüfungsrelevant Nachbereitung:
**** link:https://www.heise.de/developer/artikel/C-Insights-Template-Instanziierung-4355512.html[Template-Instanziierung]
** link:https://github.com/whzcpp2019/cpp/wiki/Arkanoid#arkanoid-version-12-konstantheit[Version 12: Konstantheit]
* Ergänzungen
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.006[Vererbung]: Abschnitt 6.1/2/3/4
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.002[Funktions-Templates]: Abschnitt 2.8
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.021[Konstantheit]: Abschnitt 21.2.2

== 5.4.

* Selbststudium (bis zur nächsten Veranstaltung zu erledigende Aufgaben):
** die erste Prüfungsvorleistung (link:https://classroom.github.com/a/dp9eys96[komplexe Zahlen]) fertigstellen
** erarbeiten Sie das neue link:https://github.com/whzcpp2019/cpp/wiki/Shapes[Shapes-Projekt] bis einschließlich Version 6
* Ergänzungen
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.007[Fehlerbehandlung]:
*** `throw` und `try/catch`: Abschnitt 7.1 - try/catch
*** `noexcept`: Abschnitt 7.1.1
*** `std::terminate` und `std::unexpected`: Abschnitt 7.1.3
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.008[`std::string`]: Abschnitt 8.8.1

== 10.4.

* Nachbesprechung Shapes (Selbststudium) bis Version 5
** Polymorphie
*** virtuelle Methoden und virtueller Default-Destruktor
** Warum Prozeduren keine Referenzen auf lokale Variablen (Speicherobjekte) zurückgeben dürfen
*** Grund: Lokale Variablen werden im Call-Stack-Frame (auch "automatischer Speicher", engl. "automatic storage") des Prozeduraufrufs abgelegt
** Ausblick auf Heap-Speicher (auch Free Store oder dynamischer Speicher genannt)
* Ergänzungen
** link:https://www.hanser-elibrary.com/doi/pdf/10.3139/9783446453869.006[Vererbung]:
*** `virtual` und Destruktor: Abschnitt 6.5.1
*** `override`: Abschnitt 21.2.11
** link:https://medium.com/fhinkel/confused-about-stack-and-heap-2cf3e6adb771[Call Stack und Heap]
** link:http://www.cs.uwm.edu/classes/cs315/Bacon/Lecture/HTML/ch10s07.html[Call Stack-Details]

== 12.4.

* link:https://github.com/whzcpp2019/cpp/wiki/Arkanoid#arkanoid-version-12-konstantheit[Konstantheit, konstante Member-Funktionen]
* link:https://github.com/whzcpp2019/cpp/wiki/Shapes#ausbaustufe-6-objekte-mit-polymorphen-methoden-richtig-benutzten[Objekte auf dem Heap und polymorphe Methoden]
* link:https://github.com/whzcpp2019/arkanoid/issues/1[Diskussion zu Macro-Frage]

== 17.4.

* *Notwendige Vorarbeiten*:
** Idee für link:../wiki/Semesterprojekt[Semesterprojekt] auswählen
* Themen
** Diskussion link:../wiki/Semesterprojekt[Semesterprojekt]
** link:https://github.com/whzcpp2019/cpp/wiki/Shapes#ausbaustufe-7-stdvector-mit-polymorphen-typen[Shapes 7: `std::vector` mit polymorphen Elementen]
** link:https://github.com/whzcpp2019/cpp/wiki/Shapes#ausbaustufe-8-abstrakte-klassen[Shapes 8: abstrakte Klassen]
* Ergäzung zu "Warum kann C++ performant sein und gut mit Hardware harmonieren"
** link:http://www.stroustrup.com/Software-for-infrastructure.pdf[Bjarne Stroustrup: Software for Infrastructure]

== 3.5.

* Diskussion <<Prüfungsvorleistung 2>>
** Bitte nutzen Sie dieses Praktikum, um Fragen zu <<Prüfungsvorleistung 2,zweiten PV>> zu diskutieren
* Praktikum; *bitte bereiten Sie sich folgende Aufgaben bitte vor dem Praktikum vor*
** link:https://github.com/whzcpp2019/cpp/wiki/Shapes#ausbaustufe-9[Shapes 9: Ausgabeoperator]
** link:https://github.com/whzcpp2019/cpp/wiki/Shapes#ausbaustufe-10-polygon[Shapes 10: Polygon]
** link:https://github.com/whzcpp2019/cpp/wiki/Shapes#ausbaustufe-11-figure[Shapes 11: Figure]
** link:https://github.com/whzcpp2019/cpp/wiki/Shapes#ausbaustufe-12-erstellen-einer-bibliothek[Shapes 12: Bibliothek erstellen]

== 8.5.

* Motivation: Dieser Code ist kein gutes C++ (auch kein gutes Java):
+
[source,cpp]
----
void f() {
   ...
   resource r;
   r.aquire("some path");
   ...
   // r benutzen
   r.read();
   ...
   r.write();
   ...
   // r freigeben
   r.close();
   ...
}
----
In Java würde man `r.close()` in einen `finally`-Block packen -- oder, noch besser, ein `try`-with-resource verwenden (und der Compiler würde automatisch ein `finally` mit entsprechendem `close` erzeugen).
+
**Problem**: In {cpp} gibt es kein `finally`! Wir wir dennoch Code schreiben können (besser noch: vom Compiler generiert bekommen), der Ressourcen immer zuverlässig schließt, das besprechen wir in diesem Abschnitt...

* link:https://github.com/whzcpp2019/cpp/wiki/Dynamische-Speicherverwaltung#dynamische-speicherverwaltung[Dynamische Speicherverwaltung]
* Lebenszeit von Speicherobjekten
* Destruktoren
* link:https://github.com/whzcpp2019/arraylist[Entwicklung eines eigenen Vector-Typen] (dynamische Liste mit Array als Elementspeicher)
* Entwicklung eines eigenen Smart-Pointer-Typen
* Raw Pointer
** link:https://vector-of-bool.github.io/2018/02/27/opt-ref.html[Probleme mit Raw Pointer] (vor allem Abschnitt "Why `T*` Is Evil")
* RAII
** Beispiel für schlechte C++-API, die RAII nicht verwendet (siehe Abschitt "Easy to Use API"): link:https://blend2d.com/[]

== 12.5.

*Abgabe <<Prüfungsvorleistung 2>>*

== 9.6.

*Abgabe link:https://github.com/whzcpp2019/cpp/wiki/Semesterprojekt[Semesterprojekt]*

== Weiterentwicklung Arkanoid

* Box2d
** link:https://github.com/whzcpp2019/cpp/blob/master/impact.pdf[siehe hier]
* Multiplayer
** mit SFML Network API

---

== Prüfungsvorleistung 2

Setzen Sie (mind.) eine der folgenden Aufgaben um:

- link:../wiki/Anagrammaufgabe[Anagrammaufgabe]
- link:../wiki/Aufgabe---Wieselprogramm[Aufgabe Wieselprogramm]
- link:../wiki/Aufgabe---Spiel-des-Lebens[Aufgabe Spiel des Lebens]

=== Rahmenbedingungen

- *Abgabe bis 12.5.*
- link:https://classroom.github.com/g/4B-WJsK2[das Ausgangs-Repository finden Sie hier]
- Sie dürfen in (kleinen) Teams arbeiten; die individuelle Leistung *muss* anhand von Commits im Repository nachweisbar sein!

---

== Irgendwann

* Themen:
** Eigente Datentypen
*** https://www.heise.de/developer/artikel/C-Core-Guidelines-Ordnung-von-benutzerdefinierten-Datentypen-4246119.html
** STL
*** https://medium.freecodecamp.org/how-i-discovered-the-c-algorithm-library-and-learned-not-to-reinvent-the-wheel-2398a34e23e3
*** http://www.fluentcpp.com/STL/
*** https://www.fluentcpp.com/2017/01/05/the-importance-of-knowing-stl-algorithms/
*** https://www.youtube.com/watch?v=2olsGf6JIkU
** Smart-Pointer
*** https://www.fluentcpp.com/2017/08/22/smart-developers-use-smart-pointers-smart-pointers-basics/
*** https://www.fluentcpp.com/2018/12/25/free-ebook-smart-pointers/
** Kosten fürs Einfügen von Elementen in std::vector: https://mortoray.com/2019/03/26/the-amortized-cost-of-vector-insert-is-3/
** Typ-Ableitung: https://www.modernescpp.com/index.php/c-insights-type-deduction
** beim Thema (Smart-)Pointer: https://www.justsoftwaresolutions.co.uk/cplusplus/object_ptr.html
** https://devblogs.microsoft.com/oldnewthing/20190318-00/?p=102324
** link:https://www.youtube.com/watch?v=43qyUASBeUc[{cpp} Weekly - Ep 102 - Learning "Modern" {cpp} - 2: Inheritance]
** Lambdas
*** https://www.heise.de/developer/artikel/C-Insights-Lambdas-4398515.html
*** https://leanpub.com/cpplambda/read_sample
*** link:https://www.youtube.com/watch?v=CjExHyCVRYg[{cpp} Weekly - Ep 152 - Lambdas: The Key To Understanding {cpp}]
** link:https://github.com/fgr/hello_opencv/[Hello-OpenCV]
** Module
*** https://vector-of-bool.github.io/2019/03/10/modules-1.html und https://vector-of-bool.github.io/2019/03/31/modules-2.html

