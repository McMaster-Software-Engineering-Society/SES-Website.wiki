All the blog posts, both on the `/blog` page and the "Latest blog posts" section of the home page, are automatically fetched from the markdown files in the `/src/content/blogPosts/` directory.

## Adding a new blog post

To add a new blog post, create a new markdown file in the `/src/content/blogPosts/` directory. The name of the file will correspond to the URL that the blog post will have (e.g. `my-blog-post.md` will create a blog post at `/blog/my-blog-post`) The markdown file should have the following frontmatter at the top of the file:

```markdown
---
draft: boolean
title: string
snippet: string
image:
  {
    src: string
    alt: string
  }
publishDate: string
category: string
author: string
tags: string[]
---
```

> If you are using images from Unsplash, then add the following to the image URL: `?&fit=crop&w=430&h=240` to ensure that the image is displayed correctly on the blog post card.
> 
> Example: `https://images.unsplash.com/photo-1667372393119-3d4c48d07fc9?&fit=crop&w=430&h=240`
> 
> These query parameters will crop the image to the specified dimensions and ensure consistency in the blog post card layout.

After adding the frontmatter, you can add the content of the blog post in markdown format below the frontmatter.

Here is an example of a blog post markdown file:

```markdown
---
draft: false
title: "How to become a Frontend Master"
snippet: "Learn how to become a frontend master with these tips and tricks."
image:
  {
    src: "https://images.unsplash.com/photo-1667372393119-3d4c48d07fc9?&fit=crop&w=430&h=240",
    alt: "frontend master",
  }
publishDate: "2022-11-07"
category: "Tutorials"
author: "Connor Lopez"
tags: [astro, tailwindcss, frontend]
---

This blog post will teach you how to become a frontend master in no time!

# Mastering HTML/CSS

...
```

Adding the new markdown file will automatically generate a new blog post on the `/blog` page and the "Latest blog posts" section of the home page.



