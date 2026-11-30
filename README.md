# Beacon Dice

A static dice roller that uses browser cryptographic randomness by default, with optional NIST Randomness Beacon and drand randomness sources. It includes six editable dice presets that can be selected together, mixed dice pools with multiple count and die-size groups, per-die symbol faces, per-group modifiers and advantage/disadvantage, and recent-roll history.

The drand option uses the latest League of Entropy mainnet round and provides a link to its public receipt. The app does not verify the round's BLS signature locally.

## Publish with GitHub Pages

The workflow in `.github/workflows/deploy.yml` enables GitHub Pages and publishes `index.html` whenever a change is pushed to `main`.

The workflow publishes only `index.html`; this README and workflow file are not copied into the website artifact.

## Update the site

Edit `index.html`, then commit and push the change to `main`. GitHub Actions will publish the update automatically.
