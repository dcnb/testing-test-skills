## Step 4: Preview Your Collection

Now comes the exciting part—let's see your collection come to life! We'll use GitHub Codespaces to preview your website.

### 📖 Theory: Jekyll builds your static site

Jekyll is a static site generator that transforms your metadata and configuration into a complete website. When you run Jekyll:

1. It reads your CSV metadata from `_data/`
2. It applies your configuration from `_config.yml`
3. It generates HTML pages with visualizations, search, and browse features
4. It serves the site locally so you can preview it

The beauty of static sites: no databases, no servers to maintain—just fast, secure HTML files!

> [!TIP]
> GitHub Codespaces provides a complete development environment in your browser with Ruby and Jekyll pre-installed. No local setup required!

### ⌨️ Activity: Build and preview your site in Codespaces

1. Click the green **Code** button at the top of your repository
1. Click the **Codespaces** tab, then **Create codespace on main**
1. Wait for the Codespace to load (this may take a minute)
1. In the terminal at the bottom, run: `bundle install` (installs dependencies)
1. Then run: `bundle exec jekyll serve`
1. When you see "Server running", click **Open in Browser** from the pop-up notification
1. Browse your collection website! Check out the Timeline, Map, and Browse pages
1. Come back here and comment on this issue with your favorite feature

<details>
<summary>Having trouble? 🤷</summary><br/>

- Codespaces may take a minute to set up the first time
- If `bundle install` fails, make sure the Codespace has finished initializing
- The site runs on port 4000 by default—Codespaces will auto-forward this port
- To stop the server, press `Ctrl+C` in the terminal
- You can restart it anytime with `bundle exec jekyll serve`

</details>
