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

Each object is an SVG file, a small icon, and one entry in a YAML file. The site builds its menus from that YAML file.

**Categories:** you can add objects to these existing categories: `arms`, `legs`, `eyes`, `eyewear`, `headgear`, `antenna`, and `backgrounds`. A new category also needs changes to `generator.html`, so open an issue before you start one.

### Step 1: Prepare Your SVG

This is important and easy to mess up, so do this first:

1. In your design tool, select all elements in your SVG.
2. Group them together (Ctrl+G / Cmd+G).
3. Export or save the SVG. The export settings depend on the tool:
   - **Illustrator or Inkscape:** set CSS Properties to "Presentation Attributes" in the export options. This ensures the styling exports correctly.
   - **Figma:** export the SVG using Figma's default export options. Step 4 shows whether it renders correctly. If it doesn't, the object may be missing or visibly broken in the bot preview.
4. Name the file using the pattern in Step 2: `dotnet-bot-<category>_<name>.svg`.

If you skip the grouping step, or the export setting for your tool, the SVG might not render correctly in the bot.

### Step 2: Add the Files

Use this layout, where `<category>` is the category folder and `<name>` describes your object:

```
objects/<category>/dotnet-bot-<category>_<name>.svg    ← main SVG
objects/<category>/icons/<icon-name>.svg               ← small icon
```

The icon and the main file don't need matching names. Step 3 links them together.

Example from the antenna category:

```
objects/antenna/dotnet-bot-antenna_go-pro.svg
objects/antenna/icons/gopro-antenna.svg
```

### Step 3: Register the Object in YAML

Open `_data/<category>.yml` (for example, `_data/antenna.yml`) and add this block at the end of the file. Replace each value with your own file names:

```yaml
- title: Your object name
  icon: your-icon-name.svg
  file: dotnet-bot-<category>_your-name.svg
```

Each `icon` and `file` value must match an existing file exactly, including capitalization and the `.svg` extension.

### Step 4: Check the Preview

1. Keep `bundle exec jekyll serve` running. It regenerates the site automatically when you save a file.
2. Refresh `http://127.0.0.1:4000/create-your-bot/` (Ctrl+F5 bypasses the browser cache).
3. Select your object's category (for example, Antenna). Your object should appear in the row with its icon.
4. Click the icon. The bot preview should show your object on the bot.
   
### Troubleshooting

**The object doesn't appear in its category row**
- Check that the YAML file name matches the category.
- Check the YAML indentation. Each entry starts with `- title:` at the left edge.
- If a change doesn't appear after refreshing, restart Jekyll once.

**The icon appears, but the object doesn't show on the bot**
- Check that the `file` value matches the main SVG exactly.
- Check that you grouped the SVG. For Illustrator or Inkscape, also check that you exported with "Presentation Attributes."

**The icon is a broken image**
- Check that the `icon` value matches a file in `objects/<category>/icons/` exactly.

**Jekyll won't start**
- Run `bundle install` first.
- If you see "port already in use", stop the other process using port 4000.
