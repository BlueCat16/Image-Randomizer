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

- Image files are processed in the browser after you select them. The app has no upload endpoint, server-side image processing, analytics, or external script dependencies.
- Selected images are not written to cookies, local storage, or a database. Temporary object URLs are used only to display the selected files and are revoked when you replace the batch or leave the page. The current batch and filename are cleared on page exit.
- A Content Security Policy blocks page-initiated network connections and external scripts, and a no-referrer policy prevents the page from sending a referrer header.
- GitHub Pages hosts the website itself and receives the normal request needed to serve it. Image Randomizer does not send selected image contents to GitHub or another service. If you select an image through a cloud-backed file provider, that provider may retrieve the file according to its own behavior.
- Privacy depends on the browser, device, hosting, and file provider. The app is designed not to transmit selected image data; no website can promise absolute security in every environment.

## Run locally

Open `index.html` in a modern browser. No build step, dependencies, or server-side code are required.

## GitHub Pages

The site deploys from the `main` branch using `.github/workflows/pages.yml`. The repository's **Settings → Pages** publishing source is set to **GitHub Actions**. Each push to `main` triggers deployment.
