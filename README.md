# Image Randomizer

Image Randomizer is a private, browser-based photo picker. Choose a group of images and let the app display one at random.

**Live app:** https://bluecat16.github.io/Image-Randomizer/

## What it does

- Select multiple images from your device, or drag and drop them onto the page.
- Display a randomly selected image in a full-screen viewer.
- Avoid repeats until you reset the roll, or turn that option off to allow repeats.
- Reset the roll to put all selected images back into the pool.
- Show the selected filename and how many images remain in the roll.
- Work with a responsive layout on mobile and desktop. Press **Escape** to close the viewer on a keyboard.
- Replace the active batch by selecting another group of images.

## Privacy and security

Images are selected, displayed, and cleared in your browser. The app does not upload or store selected images and uses no analytics or external scripts. GitHub Pages serves the website; a cloud-backed file provider may access files you choose through it.

## Run locally

Open `index.html` in a modern browser. No build step, dependencies, or server-side code are required.

## GitHub Pages

The site deploys from the `main` branch using `.github/workflows/pages.yml`. The repository's **Settings → Pages** publishing source is set to **GitHub Actions**. Each push to `main` triggers deployment.
