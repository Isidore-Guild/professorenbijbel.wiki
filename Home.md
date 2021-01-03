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
```