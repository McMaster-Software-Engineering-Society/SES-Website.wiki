There are two types of pages that the website supports: Astro (`.astro`) and MDX (`.mdx`).

For any pages of a custom look, then use an Astro-type page.
For any pages that are text-heavy (e.g., blog style), then use an MDX-type page.

## Adding an Astro `.astro` Page

`.astro` pages are built using Astro's component syntax, which allows you to mix HTML, JavaScript, and Astro components seamlessly.

To add an Astro page, add a new file with the `.astro` extension (e.g., `my-new-page.astro`) inside of the `/src/pages/` directory.

Here is an example of a `.astro`page:
```astro
---
import PageLayout from "@layouts/PageLayout.astro";
// Insert other frontmatter here
---

<PageLayout title="My Page Title">
  <p>Hello world!</p>
</PageLayout>
```

**Note**: The frontmatter, located in between the two `---` lines, is where any JavaScript/TypeScript code is to be executed. This block is executed before the HTML in the Astro file is rendered.

## Adding an MDX Page (`.mdx`)

`.mdx` pages allow you to write Markdown content with embedded JSX components. This is useful for content-heavy pages, like blog posts, where you want to mix Markdown with React components. This is useful for creating content-rich pages with embedded interactive components.

To add a Markdown page, add a new file with the `.mdx` extension (e.g., `my-new-page.mdx`) inside of the `/src/pages/` directory.

Here is an example of a `.mdx` page:
```mdx
import MarkdownLayout from '@layouts/MarkdownLayouts.astro'

<MarkdownLayout title="My Page Title">
  # This is a Heading 1
  # This is a Heading 2
  *This is in italics*
  **This is in bold**
  [this is a hyperlink](https://ses.eng.mcmaster.ca/)
</MarkdownLayout>
```

## Additional Notes

The file name is the exact path used by visitors to navigate your website. For example, if you added a new page with the filename, `my-new-page.astro`, then the URL to view the page would be https://ses.eng.mcmaster.ca/my-new-page.

If you wanted the page to be in a subcategory path, such as `/my-category/my-new-page`, then you would create a new directory in the `/src/pages/` directory, and place your page file inside of `/src/pages/my-category/`.