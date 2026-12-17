# Image Randomizer

Image Randomizer is a simple, private photo picker. Choose a group of images and let the app select one at random for you.

**Live app:** https://bluecat16.github.io/BlueCat-s-Projects-/

## What it does

- Select multiple images from your device, or drag and drop them onto the page.
- Display one randomly chosen image in a full-screen viewer.
- Turn on **No repeats until reset** to see each selected image once before the roll repeats.
- Reset the roll at any time to put every selected image back in the pool.
- See the selected image's filename and how many images remain in the current roll.
- Use the responsive interface on desktop and mobile. Press **Escape** to close the viewer on a keyboard.

## How to use it

1. Open the [Image Randomizer](https://bluecat16.github.io/BlueCat-s-Projects-/).
2. Choose photos or drop image files into the upload area.
3. Leave **No repeats until reset** checked if you want each photo to appear once per roll.
4. Select **Roll a photo**. Tap or click the image, or press **Escape**, to close it.
5. Select **Reset roll** to start over.

Choosing another batch replaces the current batch.

## Privacy

Images are read by the page in your browser only. They are not uploaded to a server, written to local storage, or retained by the app. The page creates temporary browser object URLs so it can display the images; those URLs are released when you replace the batch or leave the page. Refreshing or closing the page clears the selected images and roll state.

The website itself is hosted publicly with GitHub Pages. Only the image files you select are kept on your device; the app does not send their contents anywhere.

## Run locally

Open `index.html` in a modern browser. No build step, dependencies, or server-side code are required.

## GitHub Pages

The site deploys from the `main` branch with the workflow in `.github/workflows/pages.yml`. In the repository's **Settings → Pages**, select **GitHub Actions** as the publishing source. Future pushes to `main` trigger a deployment.
