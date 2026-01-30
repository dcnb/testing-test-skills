## Step 6: Publish to GitHub Pages

Congratulations! You've built a complete digital collection. Now let's publish it to the web using GitHub Pages—free hosting for your static site!

### 📖 Theory: GitHub Pages and Actions automate deployment

GitHub Pages hosts static websites directly from your repository. Combined with GitHub Actions, you can:

1. Push changes to your repository
2. GitHub Actions automatically builds your Jekyll site
3. The built site is published to GitHub Pages
4. Your collection is live on the web!

This means you never have to manually build or upload files—every commit triggers an automatic deployment.

> [!IMPORTANT]
> Before publishing, you need to update your `_config.yml` with the correct URL settings so links work properly.

### ⌨️ Activity: Deploy your collection to the web

1. Go to your repository **Settings** → **Pages** (in the left sidebar)
1. Under "Build and deployment", set **Source** to "GitHub Actions"
1. Open `_config.yml` and update these fields:
   - `url`: `https://[your-username].github.io`
   - `baseurl`: `/[your-repository-name]`
   - `source-code`: `https://github.com/[your-username]/[your-repository-name]`
1. Commit your `_config.yml` changes to the `main` branch
1. GitHub Actions will automatically build and deploy your site (check the **Actions** tab to watch progress)
1. After a few minutes, visit `https://[your-username].github.io/[your-repository-name]` to see your published collection!
1. Comment on this issue with a link to your live collection website

<details>
<summary>Having trouble? 🤷</summary><br/>

- Make sure GitHub Pages is enabled in your repository settings
- The URL format is important: `https://username.github.io` (no repository name in `url`)
- The `baseurl` should start with `/` and match your repository name exactly
- GitHub Actions takes 2-5 minutes to build and deploy
- If the build fails, check the Actions tab for error messages
- Your repository must be public for GitHub Pages to work (or you need a Pro account)

</details>

---

## 🎉 Congratulations!

You've completed the CollectionBuilder tutorial! You now know how to:

✅ Create and edit metadata for digital collections
✅ Configure a Jekyll static site
✅ Preview your site locally in Codespaces
✅ Customize pages and content
✅ Deploy automatically to GitHub Pages

**What's next?**

- Add more items to your metadata CSV
- Explore advanced features in the [CollectionBuilder documentation](https://collectionbuilder.github.io/cb-docs/)
- Customize your theme colors in `_data/theme.yml`
- Join the [CollectionBuilder community discussions](https://github.com/CollectionBuilder/collectionbuilder.github.io/discussions)

Happy collecting! 📚✨
