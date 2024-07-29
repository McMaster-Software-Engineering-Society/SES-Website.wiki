The Instagram embeds on the home page that display SES' latest posts are easily updated, but require manual action to insert new posts. Instagram's embed HTML code is automatically generated and given by Instagram, so a simple copy/paste of the code into the `/src/content/instagramPosts` directory is all that is needed.

## Adding a new Instagram post embed

1. While logged in, navigate to any Instagram post on the desktop website (not the mobile app)
2. Click on the ellipsis (...) button on the top right of the post

![image](https://github.com/user-attachments/assets/f2350752-ee42-43d9-9927-73aa65b878ff)

3. Click on "Embed"

![image](https://github.com/user-attachments/assets/151896cb-5933-4db0-b85e-a105db679258)

4. Click "Copy embed code" (You can choose to keep the caption in the embed or not)

![image](https://github.com/user-attachments/assets/74ba016d-d7a5-4a91-a8ef-8021c215f397)

5. Make a new `.astro` file inside the `/src/content/instagramPosts` directory. Ensure the file name uses the following convention: `post-#.astro`, where `#` is the post number. The post number is important in determining which post is newer. The website will automatically display the posts with the 3 highest post numbers. It is recommended that you look at what the highest post number is in the directory, and then make a new file with that number + 1 (e.g. if the highest post number is `post-3.astro`, then make a new file named `post-4.astro`).

6. Paste the embed code you copied from Instagram into the file you just created

7. Done! Ensure that the embed is loading correctly on local, then push your code and have it merged into `production`