If you want to add stock photos to an event, blog post, etc.

1. Find a stock photo on [Unsplash](https://unsplash.com/)
2. Right click on the image that you want, and select "Open image in new tab"
3. Copy the URL of the image, but only the part of it up until (but not including) the first `?`.

For example, the full image URL is `https://images.unsplash.com/photo-1527596428171-7885b82c91c6?q=80&w=1937&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D`, but only copy the part `https://images.unsplash.com/photo-1527596428171-7885b82c91c6`

4. When adding a new collection item (a `.md` file for a new event, blog post, etc.), refer to other items in the same directory, and apply the same image URL prefix (everything including and after the `?`) to your new image, so that the dimension crop of the image is the same.

For example, an existing blogPost item has the image URL `"https://images.unsplash.com/photo-1616530834117-9167fb0d8ebc?&fit=crop&w=430&h=240"`. Its prefix is `?&fit=crop&w=430&h=240`, which crops the image to 430x240. For the new image (such as the one mentioned above), apply the same prefix to its image URL (e.g., `"https://images.unsplash.com/photo-1527596428171-7885b82c91c6?&fit=crop&w=430&h=240"`

The purpose of this is to keep all (or the most possible) images the same dimension, to prevent oddities in aspect ratios that cause unwanted shifts in the frontend. Unfortunately, this method doesn't always work, but it is still good practice to apply.

After doing so, your image will look convert from this:

![image](https://github.com/user-attachments/assets/9a576005-957d-49ac-97f6-578f1c6499a3)

To this:

![image](https://github.com/user-attachments/assets/8a8cee14-66b0-4b71-b15e-bd3f630d42ef)