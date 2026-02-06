# Amexio Shuffle Puzzle

A sliding tile puzzle featuring the Amexio logo, built as a single-page web app with zero dependencies.

## Play

Hosted on GitHub Pages. Slide the scrambled tiles back into place to restore the Amexio logo.

### Controls

- **Click/Tap** a tile adjacent to the empty space to slide it
- **Swipe** on the puzzle area (mobile) to move tiles
- **Arrow keys** (desktop) to slide tiles
- **Preview** button toggles a ghost overlay of the solved image

### Difficulty

Choose between 3x3, 4x4, and 5x5 grids using the dropdown.

### High Scores

Your top 5 scores per grid size are saved locally in your browser (localStorage). Scores are ranked by fewest moves, then fastest time.

## Development

The entire app is a single `index.html` file with no build step or external dependencies. The Amexio logo is rendered at runtime using the Canvas API.

To run locally, open `index.html` in a browser or use any static file server:

```bash
npx serve .
```

## Deployment

The repository includes a GitHub Actions workflow (`.github/workflows/deploy.yml`) that automatically deploys to GitHub Pages on push.

To enable:

1. Go to **Settings > Pages** in your GitHub repository
2. Set **Source** to **GitHub Actions**
3. Push to `main` and the site will deploy automatically

## Tech Stack

- Vanilla HTML, CSS, JavaScript
- Canvas API for logo rendering
- localStorage for high score persistence
- GitHub Actions for CI/CD
