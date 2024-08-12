On our `/contact/sponsorship` page, everything is coded to automatically fetch a list of sponsors from a specific directory (`/src/content/pastSponsors/`). Adding sponsors to the Sponsorship page requires no additional code implementation.

## How to Add/Modify to the Past Sponsors List

1. Create a new `.md` file (with any filename), and place it inside of `/src/content/pastSponsors/`
   
2. Inside of the file, the format is as follows:

```md
---
name: "Computing Councils of Canada"
logo:
  {
    src: 
    alt: 
    backgroundColour: <optional>
  }
link: 
---
```

*Note*: For the logo `src` field, place your image file inside the `/public/contact/sponsorship/past-sponsors` directory, and write the relative path, without including the `/public` prefix

*Note*: For the logo `backgroundColor` field, it is optional, as the purpose of it is to assign a specific background colour behind the logo (according to the company's branding guidelines). If left blank, the default is a white background colour.

**Example file**

```md
---
name: "Computing Councils of Canada"
logo:
  {
    src: "/contact/sponsorship/past-sponsors/ccubed.png",
    alt: "CCubed logo",
    backgroundColour: "#1a384c",
  }
link: "https://www.ccubed.dev/"
---

```