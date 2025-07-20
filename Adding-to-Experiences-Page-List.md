On our `/experiences` page, we display a curated list of useful resource links related to student opportunities such as internships, clubs, hackathons, and more. These are presented as card-style links that help users easily navigate to various sections of our site.

The list of links is manually defined in the Astro page file at `/src/pages/experiences.astro`. Each item in the list includes a title, description, icon, and hyperlink.

## How to Add or Modify a Link

To add a new link to the `/experiences` page:

1. Open the file located at:

   ```
   /src/pages/experiences.astro
   ```

2. Locate the `links` array near the top of the file. Each object in this array represents a single card link.

3. Add a new object to the array with the following format:

   ```ts
   {
     title: "Your Link Title",
     description: "A short description of what this link leads to.",
     icon: FaYourIcon,
     href: "/your-link-path/",
   },
   ```

   - `title`: The main title text shown on the card.
   - `description`: A brief explanation of what the link is about.
   - `icon`: The icon used in the card. You must **import** this from the [Font Awesome 5](https://react-icons.github.io/react-icons/icons/fa/) or [Font Awesome 6](https://react-icons.github.io/react-icons/icons/fa6/) collection via `react-icons`.
   - `href`: The internal path or full URL the card should link to.

4. Make sure the corresponding icon is imported at the top of the file. For example:

   ```ts
   import { FaBook } from "@react-icons/all-files/fa/FaBook";
   ```

> 💡 Tip: You can browse available icons here:  
> - [Font Awesome 5 icons (fa)](https://react-icons.github.io/react-icons/icons/fa/)  
> - [Font Awesome 6 icons (fa6)](https://react-icons.github.io/react-icons/icons/fa6/)

---

### Example Addition

To add a new link for a "Resume Tips" page:

1. Add this icon import to the top of the file:

   ```ts
   import { FaRegFileAlt } from "@react-icons/all-files/fa/FaRegFileAlt";
   ```

2. Add the following object to the `links` array:

   ```ts
   {
     title: "Resume Tips",
     description: "Learn how to craft a professional resume.",
     icon: FaRegFileAlt,
     href: "/experiences/resume-tips/",
   },
   ```

Your new card will now automatically display on the `/experiences` page.