The social media icon button links fetch from the same array defined in `/src/data/social-media.ts`. Modifying the `socialMedia` array will reflect across the whole website (i.e., social media buttons on the home page, in the footer, etc.).

`socialMedia` is an array of objects that are structured in the following way:
```ts
{
  platform: string;
  icon: ReactNode;
  url: string;
}
```

Feel free to add/modify/remove social media from the array, as long as each element contains all three properties (platform, icon, url).

Icons can be fetched from [React-Icons](https://react-icons.github.io/react-icons/) by importing a specific icon by name and referencing its `IconType`.

*Note*: The method that the `react-icons` library is being imported is different than the example given on their website. Start all import statement file references with `@react-icons/all-files/`

Example:
```ts
import { FaFacebook } from "@react-icons/all-files/fa/FaFacebook";

[
  {
    platform: "Instagram",
    icon: FaInstagram,
    url: "https://www.instagram.com/mcmaster_ses/",
  },
  ...
]
```