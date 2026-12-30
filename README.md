# Roamframe 3D

Roamframe 3D turns a travel itinerary into an animated map film. Add destinations, preview your route over 3D terrain, and export a video from your browser.

<!-- Add your published GitHub Pages link here. -->

## Make a film

1. Try the built-in demo, start a new recap, or use **Import** to load a Roamframe JSON project or CSV itinerary.
2. Arrange your destinations and choose a camera style, aspect ratio, and film duration. Use **Calculate driving routes** if you want road geometry for car segments.
3. Click **Export film** and select MP4 or WebM, depending on browser support. Keep the tab open while the video renders. Your browser downloads the finished file.

Use **Save project** to download an editable JSON copy of your itinerary and settings.

## Host on GitHub Pages

1. Make a copy of `Roamframe-3D.html`, name the copy `index.html`, and upload it to the root of your repository alongside this README.
2. In the repository, go to **Settings → Pages** and choose **Deploy from a branch**.
3. Select **main** and **/ (root)**, then click **Save**. The published URL will appear in the Pages settings.

[GitHub Pages setup guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Privacy

Roamframe saves your working project in browser storage. Project and video exports are local downloads. Live maps request imagery, elevation, and label assets from third-party services. Online search sends the search text to Photon, and calculating driving routes sends segment endpoints to OSRM.

Keep itinerary files and exported videos out of a public repository unless you intend to share them.
