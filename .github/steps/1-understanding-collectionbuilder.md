## Step 1: Understanding CollectionBuilder

Welcome to CollectionBuilder! You're about to create your own digital collection website using nothing but metadata and GitHub. No software installation required—everything happens right here in GitHub Codespaces.

### 📖 Theory: What is CollectionBuilder?

CollectionBuilder is a framework for creating digital collection websites using a simple CSV metadata file. Instead of complex databases or content management systems, your collection is driven by a spreadsheet that describes your items (photos, documents, videos, etc.).

The magic happens when Jekyll (a static site generator) transforms your metadata into a beautiful, searchable website with maps, timelines, and visualizations—all generated automatically from your CSV file.

> [!NOTE]
> This repository already contains demo data from the **Psychiana Digital Collection** at the University of Idaho Library. Psychiana was a popular 20th-century mail-order "New Thought" religion founded by Frank B. Robinson in Moscow, Idaho (1928-1948). The collection includes photographs, radio programs, advertisements, and correspondence that document this unique piece of Idaho history. You'll use this demo data to learn how CollectionBuilder works, then you can replace it with your own collection.
>
> Explore the full collection at: https://www.lib.uidaho.edu/digital/psychiana/

### ⌨️ Activity: Explore the demo collection structure

1. Open the `_data` folder and click on `psychiana.csv` to see the metadata that drives this collection
1. Notice the columns: `objectid`, `title`, `format`, `description`, `latitude`, `longitude`, and more—each column adds features to your site
1. Open `_config.yml` to see the main configuration file that customizes your collection
1. Comment on this issue with one interesting thing you noticed about the metadata structure

<details>
<summary>Having trouble? 🤷</summary><br/>

- The `_data` folder contains your metadata CSV files
- Each row in the CSV represents one item in your collection
- The `objectid` column must be unique for each item
- You can view CSV files directly in GitHub's web interface

</details>
