How I've handled the first part (the pentateuch)

Split everything up by book in directories. Renamed the introduction to Inleiding. Renamed the chapters to BOOKNAME#.

From the folder containing your folders filled with XHTML files:
```bash
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<div class="plat"><table>//g' {} +
find . -type f -name "*.xhtml" -exec sed -i'' -e 's/<\/table><\/div>//g' {} +
```