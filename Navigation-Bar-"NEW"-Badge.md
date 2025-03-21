You can add a "NEW" badge icon beside any navbar item, that looks like this:

![image](https://github.com/user-attachments/assets/83806de4-7d45-4f0e-b105-348b725dee8f)

You can do so by navigating to `src\components\navbar\navbar.astro`, which the badge can be enabled for any item by adding `badge: true`.

This is the `MenuItem` object type:

```ts
export type MenuItem = {
  title: string;
  path?: string;
  dropdownItems?: {
    title: string;
    path: string;
    badge?: boolean;
    children?: {
      title: string;
      path: string;
      badge?: boolean;
    }[];
  }[];
  badge?: boolean; // Displays a 'New' badge next to the menu item
};
```

Here is an example of adding the badge to the "Blog" item:

```ts
{
  title: "Blog",
  path: "/blog/",
  badge: true,
},
```

Here is an example of adding the badge to one of the dropdown items under the "Contact" dropdown:

```ts
{
  title: "Contact",
  dropdownItems: [
    {
      title: "Academic concerns",
      path: "/contact/academic-concerns/",
      badge: true,
    },
  ],
},
```