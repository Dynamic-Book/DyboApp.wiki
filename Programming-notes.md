## PDF import
Use CLI tools to process the conversion of a PDF document to a collection of JPEG bitmap. The **poppler-utils** package provides the appropriate tools to be executed in a host shell command.

pdftocairo or pdftoppm

To extract page 10 as JPEG with quality at 90%, on a file named math-010.jpg:
```bash
pdftocairo -jpeg -jpegopt quality=90 -f 10 -l 10 Mathematiques.pdf  math
```

## Number of pages of a PDF document
```bash
pdfinfo textbook1.pdf | grep Pages | cut -d: -f2
```

Trimming of the blank spaces are needed in the output. 

## Mouse coordinates from Bash
while true; do clear; xdotool getmouselocation; sleep 0.1; done
