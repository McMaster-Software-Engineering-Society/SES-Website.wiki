
On our `/experiences/internships` & `/experiences/newGrad` pages, everything is coded to automatically fetch a list from a specific directory (`/src/content/internshipLists/` or `/src/content/newGradLists/` respectively). Adding new events to the website's list requires no additional code implementation.

## How to Add/Modify to the List

1. Create a new `.md` file (with any filename), and place it inside of `/src/content/internshipLists/` or `/src/content/newGradLists/` depending on whether your adding an internship or new-grad posting.
   
2. Inside of the file, the format is as follows:

```md
---
title: 
link: 
author: 
---
```

**Example file**

```md
---
title: "Canadian-Tech-And-Business-Internships-Summer-2025"
link: "https://github.com/IsaiahIruoha/Canadian-Tech-And-Business-Internships-Summer-2025"
author: "IsaiahIruoha"
---
```