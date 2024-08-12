On our `/experiences/hackathons` page, everything is coded to automatically fetch all McMaster and External hackathons from a specific directory (`/src/content/mcmasterHackathons/` and `/src/content/externalHackathons/`). Adding new hackathons to the website's list requires no additional code implementation.

## How to Add/Modify to the Hackathons List

1. Create a new `.md` file (with any filename), and place it inside of either:
   
    a. `/src/content/mcmasterHackathons/` for McMaster hackathons, or 
    
    b. `/src/content/externalHackathons/` for external hackathons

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
title: "DeltaHacks"
description: "McMaster's annual student hackathon for change. Encouraging students in all fields of study to come together to build real world applications that create positive change."
date: "2024-01-13"
location: "McMaster University"
link: "https://deltahacks.com/"
image: {
  src: "/experiences/hackathons/deltahacks.png",
  alt: "DeltaHacks logo"
}
---
```