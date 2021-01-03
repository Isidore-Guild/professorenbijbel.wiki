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
find . -type f -name "*.xhtml" -exec perl -pi -e 's/\(.\/[A-z]+\///g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/([0-9]+)\)\./.\1/g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/<chapter osisID="[A-z]+\/([A-z]+)([0-9]+)>/<chapter osisID="\1.\2">/g' {} +
find . -type f -name "*.xhtml" -exec perl -p00i -e 's/\n. //g' {} +

find . -type f -name "*.xhtml" -exec perl -pi -e 's/<div class="onderkop" id="toc-anchor[0-9]+"><span class="cursief">/<p>/g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/<\/span><\/div>/<\/p>/g' {} +
find . -type f -name "*.xhtml" -exec perl -pi -e 's/Hoofdstuk ([A-Z]+).<\/p>/<title>Hoofdstuk \1.<\/title>/g' {} +          
find . -type f -name "*.xhtml" -exec perl -p00i -e 's/<div class="plat">\n<div class="z">\n<div class="witregel"><\/div>\n<img src="images\/_[a-z0-9]+\.gif" alt="illustratie" class="fotolinks"\/>\n<div class="witregel"><\/div><\/div><\/div>//g' {} +
```
Then I rename the first 9 files so they start with 0, and merge them using `cat * > merged-file`