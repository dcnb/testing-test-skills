## Step 3: Configure Your Site

Great work on customizing your metadata! Now let's configure the basic settings for your collection website.

### 📖 Theory: The _config.yml file controls your site

The `_config.yml` file is Jekyll's main configuration file. It controls:

- **Site information**: title, tagline, description
- **Collection settings**: which metadata file to use
- **Organization info**: your institution or organization name
- **URL settings**: where your site will be published

When you change `_config.yml`, you're customizing how your collection appears and behaves across the entire website.

> [!IMPORTANT]
> Changes to `_config.yml` require rebuilding your site to take effect. We'll do that in the next step!

### ⌨️ Activity: Update your site configuration

1. Open the `_config.yml` file in the root of your repository
1. Edit the following fields to customize your collection:
   - `title`: Change "CollectionBuilder CSV" to "Psychiana Digital Collection" (or your own collection name)
   - `tagline`: Change to "A Mail-Order Religion from Moscow, Idaho" (or your own tagline)
   - `description`: Update to describe the Psychiana collection (or your own collection)
   - `keywords`: Update with relevant keywords like "psychiana; frank b. robinson; new thought; moscow idaho"
   - `author`: Change to "University of Idaho Library" (or your own name/organization)
   - **`metadata`**: Change from "demo-compoundobjects-metadata" to **"psychiana"** (this is the most important change!)
1. Commit your changes to the `main` branch with a message like "Configure site settings"

<details>
<summary>Having trouble? 🤷</summary><br/>

- The `_config.yml` file is in the root directory of your repository
- Edit it using GitHub's web editor (click the pencil icon)
- Be careful with indentation—YAML files are sensitive to spacing
- The `metadata:` field should be "psychiana" (without the .csv extension) to match `_data/psychiana.csv`
- Don't worry about the `url` and `baseurl` fields yet—we'll set those when we publish
- Make sure to update ALL the fields listed above for the site to work properly!

</details>
