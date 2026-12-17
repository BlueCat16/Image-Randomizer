# Image Randomizer

Image Randomizer is a private, browser-based photo picker. Choose a group of images and let the app display one at random.

**Live app:** https://bluecat16.github.io/BlueCat-s-Projects-/

## What it does

- Select multiple images from your device, or drag and drop them onto the page.
- Display a randomly selected image in a full-screen viewer.
- Avoid repeats until you reset the roll, or turn that option off to allow repeats.
- Reset the roll to put all selected images back into the pool.
- Show the selected filename and how many images remain in the roll.
- Work with a responsive layout on mobile and desktop. Press **Escape** to close the viewer on a keyboard.
- Replace the active batch by selecting another group of images.

## How to use it

1. Open the [Image Randomizer](https://bluecat16.github.io/BlueCat-s-Projects-/).
2. Choose images or drop them into the upload area.
3. Leave **No repeats until reset** enabled if you want each image to appear once per roll.
4. Select **Roll a photo** to display a random image.
5. Tap or click the photo, or press **Escape**, to close the viewer. Select **Reset roll** to start over.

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

## Keeping this README up to date

This README describes the features and privacy behavior currently shipped in the app. When future changes add, remove, or alter features, update the feature list and usage steps here. Changes that affect image handling, data storage, network access, permissions, or privacy safeguards must also be reflected in **Privacy and security** so users can see how the app works today. Update the GitHub Pages link and deployment instructions if the project URL or publishing setup changes. For the exact history of changes, see the repository's commit history.
