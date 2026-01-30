## Step 5: Customize Your Site

Your collection is live! Now let's make it truly yours by customizing the homepage and about page.

### 📖 Theory: Pages and themes make your site unique

CollectionBuilder provides several customization options:

- **Homepage**: Add a featured image and customize the layout in `pages/index.md`
- **About page**: Tell the story of your collection in `pages/about.md`
- **Theme configuration**: Adjust colors, fonts, and layout in `_data/theme.yml`
- **Navigation**: Control which pages appear in the navbar

These customizations give your collection a unique identity while keeping all the powerful features CollectionBuilder provides.

> [!NOTE]
> Your Codespaces preview automatically refreshes when you save changes, so you can see updates in real-time!

### ⌨️ Activity: Customize your About page

1. In your Codespace (or in GitHub's web editor), open `pages/about.md`
1. Edit the content to describe your collection:
   - What items does it contain?
   - Why did you create this collection?
   - Who might be interested in it?
1. Save your changes and view them in your preview (refresh if needed)
1. **Optional**: Add a featured image to your homepage by editing `pages/index.md` and setting the `featured-image` field to an `objectid` from your metadata
1. Commit your changes to the `main` branch with a message like "Customize About page"

<details>
<summary>Having trouble? 🤷</summary><br/>

- The `pages/` folder contains markdown files for each page on your site
- You can use markdown formatting (headers, bold, italic, lists, links)
- The featured image must reference a valid `objectid` from your metadata CSV
- Changes to markdown pages appear immediately—just refresh your preview
- If your preview stops working, check the terminal for error messages

</details>
