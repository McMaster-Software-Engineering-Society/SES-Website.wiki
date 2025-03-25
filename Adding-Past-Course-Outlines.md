On our `/course/past-outlines` page, everything is coded to automatically fetch all past outlines from a specific directory (`/public/past-outlines/`). Adding new course outlines to our database requires no additional code implementation.

## How to Add a New Course Outline

1. If the course outline is not a PDF (i.e., `.docx`), convert it into a PDF.
2. Ensure the PDF file size is not too large (ideally, it should not exceed 500 KB). If it is too large, put it through a PDF compressor ([Adobe's is free](https://www.adobe.com/ca/acrobat/online/compress-pdf.html))
3. Rename the PDF file to match the naming convention: `COURSE_CODE-Term-Year.pdf`. ***Capitalization is important***.<br />Example: `SFWRENG_3XB3-Fall-2024.pdf`
4. Put the PDF through a PDF to PNG converter ([pdf2png.com](https://pdf2png.com/)). This will generate a PNG image for each page of the PDF, which is used to render a preview of the PDF on the website.
5. Ensure the PNG filenames match the naming convention: `COURSE_CODE-Term-Year-Page#.png`<br />(**IMPORANT!** _The page # should not have any leading 0's. pdf2png's website might include them if the # of pages in the PDF is >= 10_).<br />The PNGs ***must*** start with the same filename as its corresponding PDF.<br />Example `SFWRENG-3XB3-Fall-2024-1.png`, `SFWRENG-3XB3-Fall-2024-2.png`, etc.
6. Place both the past outline PDF and all its corresponding PNGs inside the `/public/past-outlines/` directory. Do not create any subdirectories inside of this folder.
7. Done! Have your changes be merged into `production` through PRs, and the website should now pull your new course outline the next time it rebuilds.

## Getting New Course Outlines

Every term, we should aim to update our course outline database with each new outline that gets released with every class. This can be fetched directly from the year reps, or from the CAS Undergraduate Admin ([casug@mcmaster.ca](mailto:casug@mcmaster.ca)). There is also a drop-box form that anyone can submit their outlines (located at the bottom of the course outline page), but it's pretty much unused.