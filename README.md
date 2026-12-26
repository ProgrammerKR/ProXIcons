# ProXIcons
[![GitHub stars](https://img.shields.io/github/stars/ProgrammerKR/ProXIcons.svg)](https://github.com/ProgrammerKR/ProXIcons/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/ProgrammerKR/ProXIcons.svg)](https://github.com/ProgrammerKR/ProXIcons/network)
[![GitHub license](https://img.shields.io/github/license/ProgrammerKR/ProXIcons.svg)](https://github.com/ProgrammerKR/ProXIcons/blob/main/LICENSE)
[![GitHub issues](https://img.shields.io/github/issues/ProgrammerKR/ProXIcons.svg)](https://github.com/ProgrammerKR/ProXIcons/issues)
[![Weekly Downloads](https://badgen.net/npm/dw/proxicons)](https://www.npmjs.com/package/proxicons)
[![jsDelivr CDN](https://data.jsdelivr.com/v1/package/gh/ProgrammerKR/ProXIcons/badge)](https://www.jsdelivr.com/package/gh/ProgrammerKR/ProXIcons)
[![Version](https://badgen.net/github/release/ProgrammerKR/ProXIcons)](https://github.com/ProgrammerKR/ProXIcons/releases)
[![GitHub pull requests](https://img.shields.io/github/issues-pr/ProgrammerKR/ProXIcons.svg)](https://github.com/ProgrammerKR/ProXIcons/pulls)
[![GitHub last commit](https://img.shields.io/github/last-commit/ProgrammerKR/ProXIcons.svg)](https://github.com/ProgrammerKR/ProXIcons/commits/main)
[![GitHub repo size](https://img.shields.io/github/repo-size/ProgrammerKR/ProXIcons.svg)](https://github.com/ProgrammerKR/ProXIcons)
[![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/ProgrammerKR/ProXIcons.svg)](https://github.com/ProgrammerKR/ProXIcons)
[![GitHub language count](https://img.shields.io/github/languages/count/ProgrammerKR/ProXIcons.svg)](https://github.com/ProgrammerKR/ProXIcons)
[![Top language](https://img.shields.io/github/languages/top/ProgrammerKR/ProXIcons.svg)](https://github.com/ProgrammerKR/ProXIcons)
[![Maintenance](https://img.shields.io/maintenance/yes/2025.svg)](https://github.com/ProgrammerKR/ProXIcons)

---

_High Quality, Modern, and Lightweight Open Source Icons_

### **ProXIcons** is a clean, developer-friendly iconset crafted for modern web, app, and design projects. With over 1500+ icons and a focus on performance, ProXIcons is your go-to icon library for any creative need.

![Sample of the ProXIcons icon collection](preview.png)

## What's New in ProXIcons

### v1.4.4 (Latest Release)

- Minor bug fixes for performance and readability.
- JavaScript Support: Full type definitions for better developer experience.
- Performance Boost: Reduced bundle size by 15% with advanced SVG optimization.
- Accessibility: Improved ARIA support for screen readers.
- See [Icon categories](#icon-categories) for the regular, solid and logo assets in the npm package.

### v1.4.3

- Fixed version conflicts and updated metadata.
- Enhanced build system with faster development scripts.
- Optimized SVG handling using svgo for smaller file sizes.
- Minor bug fixes for cross-browser compatibility.

### v1.3.0

- Initial release with 1600+ unique icons.
- Introduced regular, solid, and brand variants.
- Added Web Component for easy integration.

---
  
## Installation

### Via CDN

For a plain HTML page, put this stylesheet in the document's `<head>`.
The stylesheet loads its own font files. No JavaScript is required.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/proxicons@1.4.4/css/proxicons.min.css">
```

### Via npm

```sh
npm install proxicons@1.4.4
```

If your bundler supports CSS imports, load the stylesheet once in your app entry point.

```js
import 'proxicons/css/proxicons.min.css';
```

### Manual download

Copy both [css](css/) and [fonts](fonts/) into the same directory in your
public assets. For example, link to `/icons/css/proxicons.min.css` and keep
the fonts in `/icons/fonts/`. The stylesheet uses relative URLs.

## Usage

### Icon categories

Use two classes for each font icon. The first, `px`, selects the font.
The second selects a glyph. Its name matches the SVG filename without `.svg`.

| Category | Example classes | SVG file |
| --- | --- | --- |
| [Regular](svg/regular/) | `px px-bulb` | [Light bulb](svg/regular/px-bulb.svg) |
| [Solid](svg/solid/) | `px pxs-bulb` | [Filled light bulb](svg/solid/pxs-bulb.svg) |
| [Logos](svg/logos/) | `px pxl-github` | [GitHub logo](svg/logos/pxl-github.svg) |

Browse the [sample gallery](https://codepen.io/Prog-Kanishk-Raj/pen/ByaXdmq).
Check the corresponding folder before switching variants. Some icons appear in only one category.

### HTML and accessibility

When text already describes the icon, hide the decorative glyph from assistive
technology. For an icon-only button, give the button an accessible name.

```html
<p><i class="px px-bulb" aria-hidden="true"></i> Tip: save your changes.</p>
<a href="https://github.com/ProgrammerKR/ProXIcons">
  <i class="px pxl-github" aria-hidden="true"></i> ProXIcons on GitHub
</a>
<button type="button" aria-label="Search">
  <i class="px px-search" aria-hidden="true"></i>
</button>
```

### Customization

Font icons inherit `color` and `font-size`. Set them on a class you control
or use a size utility such as `px-lg` (3rem). Add `px-rotate-90` for a quarter
turn or `px-spin` for continuous rotation. Include a text status and respect
the user's motion preference.

```html
<i class="px pxs-bulb idea" role="img" aria-label="Idea"></i>
<span role="status">
  <i class="px px-refresh px-spin" aria-hidden="true"></i> Updating
</span>
```

```css
.idea {
  color: #6141ad;
  font-size: 1.5rem;
}

@media (prefers-reduced-motion: reduce) {
  .px.px-spin { animation: none; }
}
```

### React

After importing the CSS once, use `className` for the same two classes.

```jsx
function SearchButton({ onSearch }) {
  return (
    <button type="button" aria-label="Search" onClick={onSearch}>
      <i className="px px-search" aria-hidden="true" />
    </button>
  );
}
```

### Vue and Angular

Use the same HTML classes in Vue and Angular templates. Load the stylesheet
once in the Vue app entry point or add
`node_modules/proxicons/css/proxicons.min.css` to the Angular project's global
`styles` array. The regular, solid and logo examples above work without a
custom element.

### Mobile and standalone SVGs

On a mobile web page, copy [px-search.svg](svg/regular/px-search.svg)
to `/icons/` and size the touch target separately from the artwork.

```html
<button type="button" aria-label="Search" style="min-width: 44px; min-height: 44px">
  <img src="/icons/px-search.svg" alt="" width="24" height="24">
</button>
```

The button supplies the name, so the image has empty alt text. For a standalone
image that conveys information, use meaningful alt text. In a native app,
import the SVG through the platform's vector asset tools and label the control
using its accessibility API.

## Frequently asked questions

**Why does a square appear instead of the icon?**

Check that both the stylesheet and the font loaded in your browser's Network
panel. For a self-hosted copy, verify the relative path to `../fonts/`.

**Why is a solid icon or logo missing?**

Keep the base `px` class. For a filled bulb, use `px pxs-bulb`. For a logo,
use the `pxl-` prefix and check the [logos directory](svg/logos/).

**Do I need to register a custom element?**

No. The font examples use CSS alone. The 1.4.4 JavaScript bundle registers
`box-icon` and requests a different set of SVG paths. For the artwork shipped
here, use the stylesheet or link directly to the SVG files.


## Contributing

We love contributions! Whether it's adding new icons, fixing bugs, or improving documentation, your help makes ProXIcons better.

### How to Contribute

1. Fork the repository.

2. Clone your fork:

````bash
git clone https://github.com/ProgrammerKR/ProXIcons.git
````

3. Install dependencies:

````bash
npm install
````

4. Make changes and test locally:

````bash
npm start
````

5. Submit a pull request with a clear description.


## Contribution Ideas

We’d love your help to make **ProXIcons** even better! Whether you're a designer, developer, or enthusiast, here are some great ways to contribute:

- **Found a bug?** [Report it here](https://github.com/ProgrammerKR/ProXIcons/issues)
- **Have a feature idea?** [Suggest it here](https://github.com/ProgrammerKR/ProXIcons/issues/new)
- **Ready to dive in?** [Read our Contribution Guide](./CONTRIBUTING.md)

### Ways You Can Contribute

- **Design New Icons**: Submit original SVG icons following our [Icon Guidelines](./ICON_GUIDELINES.md)
- **Fix Bugs**: Help resolve open issues from the [Issues page](https://github.com/ProgrammerKR/ProXIcons/issues)
- **Add Translations**: Help localize the Customizer UI to more languages
- **Build New Features**: Add animations, export options (like WebP), or integrate with more frameworks
- **Improve Docs**: Enhance the documentation, examples, or tutorials

Every contribution counts — big or small!

#### Read our Contributing Guide (./CONTRIBUTING.md) for detailed steps.


### Our Amazing Contributors

Thanks to everyone who’s helped shape ProXIcons! 

[Insert dynamic contributor list or avatars]

> Want to see your name here? Contribute today!


## Development Setup

For developers looking to work on ProXIcons locally:

1. Clone the repo:

````bash
git clone https://github.com/ProgrammerKR/ProXIcons.git
````

2. Install dependencies:

````bash
npm install
````

3. Run the development server:

````bash
npm start
````

4. Build for production:

````bash
npm run build
````

### Available Scripts

- `npm start` starts the webpack development server.
- `npm run build` builds the JavaScript bundle.


## Community & Support

- Join our growing community to share ideas, get help, or showcase your projects using ProXIcons

- Discord: Join our Discord server for real-time discussions.

- GitHub Discussions: Participate in Discussions for feature requests and Q&A.

- Twitter/X: Follow us at ```@Prog_KanishkRaj``` for updates and tips.

- Email: Reach out at `programmerkr.123@gmail.com` for direct support.


### Reporting Issues

- Found a bug? Open an issue with details (OS, browser, steps to reproduce).

- Have a feature idea? Submit a feature request.


## License

ProXIcons is fully open-source with permissive licenses:

- **Icons**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Fonts**: [SIL OFL 1.1](https://scripts.sil.org/OFL)
- **Code & Other Files**: [MIT License](https://opensource.org/licenses/MIT)

[View Full License](https://github.com/ProgrammerKR/ProXIcons/blob/main/LICENSE)


## Why Choose ProXIcons?

- Lightweight: Optimized SVGs and minimal CSS/JS footprint (~50KB minified).

- Flexible: Supports CSS, Web Components, and framework integrations.

- Customizable: Extensive options for colors, sizes, animations, and more.

- Community-Driven: Built with input from developers and designers worldwide.


## Roadmap

Here’s what’s coming next for ProXIcons:

- Icon Customizer v2 with export to Figma and Sketch.

- CLI tool for batch icon generation.

- Support for animated SVG icons.

- Localization for Customizer UI (Spanish, French, etc.).

- Integration with design tools like Adobe XD.


Check our Roadmap for progress and vote on features!


## Acknowledgments

- Inspired & forked from Boxicons. 

- Special thanks to our contributors and users for their feedback and support.


ProXIcons is more than an icon library—it’s a community-driven tool to make your projects shine. Star the repo, contribute, or share your creations with us! 

[Back to Top](#proxicons)
