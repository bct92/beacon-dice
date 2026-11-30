# Beacon Dice

A static dice roller that uses browser cryptographic randomness by default, with an optional NIST Randomness Beacon source. It includes six editable dice presets, per-die symbol faces, modifiers, advantage/disadvantage, and recent-roll history.

## Publish with GitHub Pages

The workflow in `.github/workflows/deploy.yml` publishes `index.html` whenever a change is pushed to `main`. In the repository settings, enable GitHub Pages and select **GitHub Actions** as the source.

The workflow publishes only `index.html`; this README and workflow file are not copied into the website artifact.

## Update the site

Edit `index.html`, then commit and push the change to `main`. GitHub Actions will publish the update automatically.
