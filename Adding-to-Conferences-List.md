On our `/experiences/conferences` page, everything is coded to automatically fetch a list from a specific directory (`/src/content/conferences/`). Adding new conferences to the website's list requires no additional code implementation.

## How to Add/Modify to the Conferences List

1. Create a new `.md` file (with any filename), and place it inside of `/src/content/conferences/`
   
2. Inside of the file, the format is as follows:

```md
---
title: 
description: 
date: 
location: 
link: 
image: {
  src: 
  alt: 
}
---
```
*Note*: For the image `src` field, place your image file inside the `/public/experiences/conferences/` directory, and write the relative path, without including the `/public` prefix

**Example file**

```md
---
title: "Canadian Undergraduate Technology Conference"
description: "The CUTC focuses on the educational perspective of the technology industry, with the opportunity to network, learn, and engage with other students and professionals."
date: "2023-05-06"
location: "OneEleven, Toronto, ON"
link: "https://www.cutc.ca/"
image: { src: "/experiences/conferences/cutc.jpeg", alt: "CUTC logo" }
---
```