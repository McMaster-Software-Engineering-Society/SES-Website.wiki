On our `/events` page, everything is coded to automatically fetch a list from a specific directory (`/src/content/events/`). Adding new events to the website's list requires no additional code implementation. Normally, you can just copy the description from our Instagram posts.

## How to Add/Modify to the Events List

1. Create a new `.md` file (with any filename), and place it inside of `/src/content/events/`
   
2. Inside of the file, the format is as follows:

```md
---
title: 
startDateTime: 
endDateTime: 
location: 
googleMapsLink: 
image: {
  src: 
  alt: 
}
link: 
---

Description goes here

```

*Note*: For the image `src` field, place your image file inside the `/public/events/` directory, and write the relative path, without including the `/public` prefix

**Example file**

```md
---
title: "Software Touches Grass"
startDateTime: "2024-09-10 17:30"
endDateTime: "2024-09-10 18:30"
location: "Cootes Paradise"
googleMapsLink: "https://maps.app.goo.gl/NABe7i6EtrnaUhS8A"
image: {
  src: "/events/hiking-trail.png"
  alt: "Hiking trail"
}
link: "https://forms.gle/XXXXXXXXXXXXX"
---

Meet us outside Les Princes Hall for a retreat into nature through a scenic hiking trail.
Hike and chat with your fellow software engineering students, and meet new friends along the way!

```