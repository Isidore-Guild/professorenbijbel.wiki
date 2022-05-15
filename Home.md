How I've handled the first part (the pentateuch)

Split everything up by book in directories. Renamed the introduction to Inleiding. Renamed the chapters to BOOKNAME#.

From the folder containing your folders filled with XHTML files, do all of these commands one by one:
```bash
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<div class="plat"><table>//g' {} +
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<\/table><\/div>//g' {} +
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<\/html>/<\/chapter>/g' {} +
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<\/body>//g' {} +
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<link href="template.css" type="text\/css" rel="stylesheet"\/>//g' {} +
```
then as one block:
```
find . -type f |
while IFS= read -r file
do
awk '{gsub(/ody>/,FILENAME)} 1' "$file" > "${file}.$$" &&
    mv "${file}.$$" "$file"
done
```

Then again one by one
```
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<b.\//<chapter osisID="/g' {} +
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<chapter osisID=">//g' {} +
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/.xhtml/>/g' {} +
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<html xmlns="http:\/\/www.w3.org\/1999>">//g' {} +
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<!DOCTYPE html PUBLIC "-\/\/W3C\/\/DTD XHTML 1.1\/\/EN" "http:\/\/www.w3.org\/TR>11\/DTD>11.dtd">//g' {} +
```
Now the fun part begins:
```
find . -type f -name "*.xhtml" -exec perl -pi -e 's/<td colspan="1">([0-9]+.)/<verse osisID="(BESTANDSNAAM).\1">/g' {} +
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<\/td><\/tr>/<\/verse>/g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/<tr valign="top"><td colspan="1">[A-z ,.:]+(<span class="cursief">[A-z ,.:0-9]+<\/span>)*<\/td>//g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/<verse /\n<verse /g' {} +
find . -type f -name "*.xhtml" -exec perl -p00i -e 's/<\/verse> \n<td colspan="1">/ /g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/<td colspan="1">/<verse osisID="(BESTANDSNAAM).1.">/g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/<verse osisID="\(BESTANDSNAAM\).[0-9]+.">([A-z, .:0-9?!;()-]|(<span class="[a-z]+">|<\/span>))+<\/td>//g' {} +
find . -type f -name "*.xhtml" -exec perl -p00i -e 's/Hoofdstuk ([A-Z]+).<\/span><\/div>\n<div class="onderkop" id="toc-anchor[0-9]+"><span class="cursief">([A-z0-9 .,()óäéèöüë-]+)<\/span><\/div>/<title>Hoofdstuk \1.<\/title><p>\2<\/p>/g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/<div class="kop" id="toc-anchor[0-9]+"><span class="cursief">Caput [A-Z]+.//g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/Hebraice [A-z ]+.<\/div>//g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/<div class="deel" id="toc-anchor[0-9]+">[A-z e]+//g' {} +
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<head><title\/>//g' {} +
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<\/head>//g' {} +
```
then as one block:
```
find . -type f |
while IFS= read -r file
do
awk '{gsub(/BESTANDSNAAM/,FILENAME)} 1' "$file" > "${file}.$$" &&
    mv "${file}.$$" "$file"
done
```
then again one per one
```
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/.xhtml//g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/\(.\/[A-z0-9]+\///g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/([0-9]+)\)\./.\1/g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/<chapter osisID="[A-z0-9]+\/([A-z0-9]+)([0-9]+)>/<chapter osisID="\1.\2">/g' {} +
find . -type f -name "*.xhtml" -exec perl -p00i -e 's/\n. //g' {} +

find . -type f -name "*.xhtml" -exec perl -pi -e 's/<div class="onderkop" id="toc-anchor[0-9]+"><span class="cursief">/<p>/g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/<\/span><\/div>/<\/p>/g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/Hoofdstuk ([A-Z]+).<\/p>/<title>Hoofdstuk \1.<\/title>/g' {} +          
find . -type f -name "*.xhtml" -exec perl -p00i -e 's/<div class="plat">\n<div class="z">\n<div class="witregel"><\/div>\n<img src="images\/_[a-z0-9]+\.gif" alt="illustratie" class="fotolinks"\/>\n<div class="witregel"><\/div><\/div><\/div>//g' {} +
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<\/verse><tr valign="top">/<\/verse>/g' {} +
```
Then I rename the first 9 files so they start with 0, and merge them using `cat * > merged-file`

----
During volume 2 and 3, I had to use these to clean things up:
```
#Single digit:
find . -type f -name "*.xhtml" -exec perl -pi -e 's/"([0-9A-Z]+)\.([0-9])([0-9]+)\."/"\1.\2.\3"/g' {} +

#Double digit
find . -type f -name "*.xhtml" -exec perl -pi -e 's/"([0-9A-Z]+)\.([0-9][0-9])([0-9]+)\."/"\1.\2.\3"/g' {} +

#Chapter title
find . -type f -name "*.xhtml" -exec perl -pi -e 's/<chapter osisID="([0-9A-Z]+)([0-9])\.([0-9])">/<chapter osisID="\1.\2\3">/g' {} +

#XML
find . -type f -name "*" -exec sed -i'' -e 's/<?xml version="1.0" encoding="utf-8"?>//g' {} +
```
----


I clean out the notes xhtml file until I simply have divs like this:
```XML
<div id="n002">Vertaling: Aan het bij C.N. Teulings te '<hi type="italic">s-Hertogenbosch</hi> gedrukte werk: BIBLIA SACRA VETERIS TESTAMENTI, dat is: DE HEILIGE BOEKEN VAN HET OUDE VERBOND, Vulgaat en Nederlandsche Vertaling met Aanteekeningen, verleenen Wij onze goedkeuring.</div>
```
within a root element. 

This usually requires a regex like:
```
<div class="voetnoten"><a class="footnote-link zz_voetnootcijfer" href="_[a-z0-9_-]+\.xhtml#n[0-9]+T" id="n([0-9]+)">[0-9]+<\/a>

<div id="n\1">
```

I remove all newlines so the Java code doesn't count empty elements.

```java
package com.company;

import org.w3c.dom.*;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.transform.Result;
import javax.xml.transform.Transformer;
import javax.xml.transform.TransformerFactory;
import javax.xml.transform.dom.DOMSource;
import javax.xml.transform.stream.StreamResult;
import java.io.File;

public class Main {

    public static void main(String[] args) throws Exception {
        File bible = new File("1pentateuch.xml");
        File comment = new File("1pentateuch_notes.xml");
        DocumentBuilderFactory dbf = DocumentBuilderFactory.newInstance();
        DocumentBuilder db = dbf.newDocumentBuilder();
        Document bibleDoc = db.parse(bible);
        Document commentDoc = db.parse(comment);

        NodeList aList = bibleDoc.getElementsByTagName("a");
        NodeList divList = commentDoc.getElementsByTagName("div");

        //n004 -> 2

                //System.out.println(commentDoc.getFirstChild().getChildNodes().item(2).getTextContent());

        for (int temp1 = 0; temp1 < aList.getLength(); temp1++)
        {
            Node node = aList.item(temp1);

            if(node.getNodeType() == Node.ELEMENT_NODE)
            {

                String id = node.getAttributes().getNamedItem("id").getTextContent().toString();
                String value = node.getTextContent().toString();
                Integer number = Integer.parseInt(value);

                String text = commentDoc.getFirstChild().getChildNodes().item(number-1).getTextContent();

                //aList
                String footnote = "<note n=\"" + value + "\">" + text + "</note>";
                node.setTextContent(footnote);

                System.out.println(node);
                System.out.println(node.getTextContent());

            }
        }
        Transformer transformer = TransformerFactory.newInstance().newTransformer();
        Result output = new StreamResult(new File("output.xml"));
        DOMSource input = new DOMSource(bibleDoc);

        transformer.transform(input, output);
    }
}
```