# mod-dotnet-bot

This is the repository for the [mod-dotnet-bot.net](https://mod-dotnet-bot.net) website.

Create your own coding companion by modifying the dotnet-bot.

Visit the [mod-dotnet-bot.net](https://mod-dotnet-bot.net) site to get started.

If you found a bug or want to request new parts for the dotnet-bot, submit an issue!

The source code is licensed under [MIT](LICENSE). The dotnet-bot illustrations in this repo are licensed under the [CC0 1.0 Universal license](https://creativecommons.org/publicdomain/zero/1.0/).

## Installation

1. Clone repo: `git clone https://github.com/dotnet-foundation/mod-dotnet-bot.git [your-project-folder]`
2. Install jekyll: `bundle install`
3. Install npm dependencies: `npm install`
4. Start jekyll: `bundle exec jekyll serve`
5. Site should be accessible at `http://127.0.0.1:4000`

## Adding New Objects

Before you add objects, understand the structure: each object is an SVG file with metadata. You'll prepare the SVG first, then add it to the repo.

### Step 1: Prepare Your SVG

This is important and easy to mess up, so do this first:

1. In your design tool (Illustrator, Inkscape, Figma, etc.), select all elements in your SVG.
2. Group them together (Ctrl+G / Cmd+G).
3. Export or save the SVG with these settings:
   - CSS Properties: set to "Presentation Attributes"
   - This ensures the styling exports correctly
4. Save the file with a simple name, for example `antenna.svg`.

If you skip this, the SVG might not render correctly in the bot.

### Step 2: Add Your SVG Files

1. Create a folder for your object category if it doesn't exist: `objects > [desired-category]` (for example, `objects > antenna`).
2. Add your prepared SVG file to this folder.
3. In the same folder, create an `icons` subfolder.
4. Add a small icon version of your SVG to `objects > [category] > icons`.

### Step 3: Register Your Object

Create or update the YAML metadata file for your category.

**File location:** `_data > [category].yml` (for example, `_data > antenna.yml`)

**File format:**

```yaml
- title: "Object Name"
  icon: "antenna.svg"                # Icon file in objects/[category]/icons/
  file: "dotnet-bot-antenna_01.svg"  # Main SVG file in objects/[category]/
```

Save the file. Your object is now registered.

### Step 4: Test Your Changes

1. Restart Jekyll: stop it (Ctrl+C) and run `bundle exec jekyll serve` again.
2. Open `http://127.0.0.1:4000` and find your new object in its category.
3. Check that the icon shows in the list and the full SVG renders on the detail page.

If the object doesn't appear, see the troubleshooting section below.

### Troubleshooting

**The object doesn't appear on the site**
- Check that the YAML file name matches your category (for example, `antenna.yml`).
- Check the YAML syntax: look for missing colons and incorrect indentation.
- Restart Jekyll after every change.
- Check that the file names in your YAML exactly match the actual file names, including capitalization and the `.svg` extension.

**The SVG doesn't render or looks broken**
- Check that you grouped all elements before exporting.
- Check that CSS Properties was set to "Presentation Attributes" during export.
- Check that the SVG is in the `objects > [category]` folder.
- Open the SVG directly in a browser to confirm it's valid.

**The icon doesn't show in the list**
- Check that the icon file exists in `objects > [category] > icons`.
- Check that the icon filename in the YAML matches the file exactly.
- The icon should be a smaller version of the main SVG, with a similar design.

**Jekyll won't start**
- Run `bundle install` first.
- Make sure the previous Jekyll process has stopped before starting a new one.
- If you see "port already in use", stop the process using port 4000 and try again.
