## Step 2: Add Your Metadata

Now that you understand how CollectionBuilder works, it's time to customize the metadata for your own collection!

### 📖 Theory: Metadata is the heart of your collection

Your CSV metadata file is the single source of truth for your entire digital collection. Each row represents one item, and the columns provide information that:

- Describes the item (title, description, creator, date)
- Links to digital files (images, PDFs, videos hosted anywhere on the web)
- Enables visualizations (latitude/longitude for maps, dates for timelines)
- Organizes browsing (subjects, locations, formats)

The Psychiana demo collection contains 66 items including photographs of Frank B. Robinson and his staff, radio programs, flyers, and business documents. Notice how the latitude/longitude fields enable a map showing locations across the United States where Psychiana materials were created or distributed.

> [!TIP]
> You can start by editing the existing Psychiana demo metadata, or replace it entirely with your own CSV file following the same column structure.

### ⌨️ Activity: Customize your metadata

1. Open the `_data/psychiana.csv` file in GitHub's web editor
1. Edit at least **one row** of the Psychiana metadata:
   - Change a `title` to something new
   - Update a `description`
   - Modify a `subject` field
1. Commit your changes directly to the `main` branch with a commit message like "Update collection metadata"

<details>
<summary>Having trouble? 🤷</summary><br/>

- Click the pencil icon (✏️) in the top right to edit the CSV file
- Make your changes directly in the web editor
- Scroll to the bottom and click "Commit changes"
- If you want to add your own items, make sure each has a unique `objectid`
- For now, keep the same column structure as the demo

</details>
