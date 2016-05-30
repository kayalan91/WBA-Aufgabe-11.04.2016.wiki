Welcome to the WBA-Aufgabe-11.04.2016 wiki!


**Erklären Sie die Unterschiede geläufiger Standards für Zeichensätze im Web!**

Verschiedene Zeichensätze unterstützen unterschiedlich viele verschiedene Zeichen.
Definieren eine Menge von Zeichen, einen Zeichenvorrat.

**Erklären Sie das Konzept von Auszeichnungssprachen (Markup Languages)!**

Mit Auszeichnungssprachen werden Eigenschaften, Zugehörigkeiten und Darstellungsformen von Abschnitten eines Textes oder einer Datenmenge beschrieben.

Sind definiert durch:
- syntax: bescheibt Möglichkeiten und Einschränkungen des Vokabulars
- semantik: wird durch schemaprozessor interpretiert, strukturieren automatisierte Verarbeitung, versehen inhalte/text mit meta/zusatzinfos, die interpretiert werden können


**Was versteht man unter Marshalling?**

Marshalling ist das Umwandeln von strukturierten oder elementaren Daten in ein Format, das die Übermittlung an andere Prozesse ermöglicht.

**Erklären Sie die Rolle und Bedeutung von Schemasprachen für den Datenaustausch im Web!**
_Schemasprache_:
* formale Sprache zum Ausdruck eines Schemas
* definieren Grammatik für eine Auszeichnungssprache

Bilden Standard für: Austausch von Daten, Gewinnung von Information, Interpretation & Bedeutung

**Erklären Sie den Unterschied zwischen Wohlgeformtheit und Gültigkeit von XML Dokumenten!**

_Wohlgeformtheit_: Datei die Regeln von XML korrekt einhält, erfüllt syntaktische Anforderungen

_Gültigkeit_: Wohlgeformt und zusätzlich noch validierbar / erfüllt die im Schema festgelegten Anforderungen


**Was ist ein Element in einem XML Dokument?**

Die <tag> s werden in XML als Elemente bezeichnet. Sie können selber noch Unterelemente beinhalten.

* Behälter für Informationen, gefüllt nach Schemaregeln
* definiert hierarch Struktur


**Erklären Sie das Konzept der namespaces!**

Namespaces definieren Gültigkeitsbereiche.
Verschiedene Tags können in verschiedenen Namespaces unterschiedliche Bedeutungen haben.
Sie werden durch URLs gekennzeichnet. Die URL muss dabei nicht existieren.

- bildet
-- Baumstruktur für Bezeichner von Obj
-- zunehmnde Verästelung gibt zugriff auf Bezeichner
- kapselt:
-- unterschiedliche Elemente mit gleichen Bezeichnern


**Erklären Sie den folgenden regulären Ausdruck recipe (title,date,ingredient*,preparation,comment?,  nutrition,related*)!**

Ein Rezept besteht aus:
- 1 Titel
- 1 Datum
- 0-n Zutaten
- 1 Zubereitung
- (0-n) opt Kommentare
- 1 Nährwerte (Liste, Teelle...)
- 0-n verwandten Rezepten (oder andere Datenstruktur)



**Entwerfen Sie eine XML Sprache für Fahranweisungen. Als Beispiel für Fahranweisungen mag [driving.txt](https://www.dropbox.com/s/8ko0tpl16sfoj39/driving.txt?dl=0) dienen. Auch wenn grob-granulare Lösungen möglich sind, sollte hier eine fein-granulare Lösung entwickelt werden, damit eine automatische Verarbeitung etwa durch einen "Navigationsassistenten" möglich wäre. Konvertieren Sie driving.txt in die von Ihnen entwickelte XML Sprache!**
```
<map>
  <start></start>
  <end></end>
  <totaltime></totaltime>
  <totaldistance></totaldistance>
  <navigation>
    <spot>
      <direction></direction>
      <description></desription>
      <length></length>
    </spot>
  </navigation>
</map>
```
### Alternativansatz
```
<meta>
<start adress>
<dest adress>
<total_distance distance>
<tottal_time time>
</dest>
<collection type="steps">

<step id/number (0,1,2,3,4,5,6,7,8,9)*>
    <action>
    <waypoint>
    <distance type=(km, m, miles,...)>Number</distance>
</step>

<action>
    <name>(Start, Stay, Turn, Merge, Take, Exit, End)</name>
    <direction> <attribute Slight> Left, Right, Straight </direction>
</action>

<waypoint>
    <direction>onto, to, the, ...
    <road>
    <direction>[road|city]*     
</waypoint>

<adress>
    <name>
    <road> [a-z]* / String
    <number> [1,9]* | [0,9]*
    <city> [a-z]* / String
    <state> [a-z]* / String
    <country> [a-z]* / String
</adress>
```
**Entwerfen Sie eine Schemasprache für die in der vorigen Aufgabe entwickelte XML Sprache!**



**Schreiben Sie ein gültiges Instanzdokument für das Schema [movies.xsd](https://www.dropbox.com/s/rudgdxm68k0v6p3/movies.xsd?dl=0), das jedes deklarierte Element mindestens einmal verwendet!**

```
<movies>
    <movie>
        <title>Interstellar</title>
        <length>142</length>
        <year>2014</year>
        <cast>...
            <person id="XYZ">
                <name>Matthew McConaughey</name>
                <birth>04. November 1969</birth>
                <star>
                    <award>Goldenes Kalkb 2014</award>
                    <award>Silberzwerg - Bergarbeiter Filmklub Duisburg </award>
                </star>
            </person>
        </cast>
    </movie>
</movies>
```


**Betrachten Sie die XML Schema Definition der Sprache XSLT 2.0 (Auch wenn eine Auseinandersetzung mit der Sprache XSLT in diesem Kapitel sinnvoll wäre, ist ein **Verständnis von XSLT zur Bearbeitung der Übungsaufgabe nicht erforderlich)!**


**Erklären Sie die Definition des comment Elements inklusive der Typen auf die die Definition Bezug nimmt!**
```
<comment:xsl>blahblah</xsl:comment>
```


Das comment-Element wird benutzt um Kommentare in XML zu schreiben. Diese können Codezeilen beschreiben oder als anderweitige Notizen genutzt werden. <!-- Kommentar -->

**Erklären Sie das Inhaltsmodell des function Elements!**

hier darf ja jeder was reinschreiben