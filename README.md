# Stackmark

<div align="center">

**A clean, focused bookmark manager for developers and engineering teams.**

[Live demo](https://pushkarkumarsaini2006.github.io/Bookmark-Manager/) · [Report an issue](https://github.com/pushkarkumarsaini2006/Bookmark-Manager/issues)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=1a1a1a)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

</div>

## Overview

Stackmark is a lightweight engineering bookmark library built with plain HTML, CSS, and JavaScript. It provides a polished workspace for organizing documentation, tools, learning resources, and frequently used developer sites.

The app runs entirely in the browser and stores library data locally with `localStorage`; no account, backend, or external API is required.

## Features

- Add, search, and remove bookmarks
- Organize resources with custom categories
- Filter bookmarks by category or recently added items
- View library totals and weekly additions
- Automatically display site favicons
- Use starter data on first launch
- Keep data after refreshing or reopening the page
- Validate HTTP and HTTPS URLs before saving
- Use an accessible, responsive interface on desktop and mobile

## Technology

- **HTML5** — semantic structure and native dialog elements
- **CSS3** — responsive layout, component styling, and animations
- **Vanilla JavaScript** — state management, filtering, and persistence
- **Browser Local Storage** — private client-side data storage

There are no runtime dependencies or build steps.

## Getting Started

### Open locally

1. Clone the repository:

   ```bash
   git clone https://github.com/pushkarkumarsaini2006/Bookmark-Manager.git
   cd Bookmark-Manager
   ```

2. Open `index.html` directly in a modern browser.

For the most consistent local experience, serve the project with a static server:

```bash
# Python 3
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Usage

1. Select **Add bookmark**.
2. Enter a name, website URL, description, and category.
3. Save the bookmark to add it to the library.
4. Use the search field or sidebar filters to find resources.
5. Add new categories or remove existing non-default categories from the sidebar.

> Data is stored in the current browser profile. Clearing browser storage or using a private session may remove or hide saved bookmarks.

## Deployment

Because Stackmark is a static application, it can be deployed to GitHub Pages or any static web host.

### GitHub Pages

1. Push the project to the repository's `main` branch.
2. Open **Settings → Pages**.
3. Set **Source** to **Deploy from a branch**.
4. Select `main` and the root directory.
5. Save the configuration.

## Project Structure

```text
Bookmark-Manager/
├── index.html    # Application markup, styles, and behavior
├── favicon.svg   # Browser and tab icon
├── LICENSE       # MIT license
└── README.md     # Project documentation
```

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Make your changes and test them in a browser.
4. Commit and push the branch.
5. Open a pull request describing the change.

## License

This project is licensed under the [MIT License](LICENSE).
