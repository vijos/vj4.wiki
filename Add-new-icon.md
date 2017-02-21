1. Install our [Fontello](http://fontello.com) based optimize utility:

   ```bash
   npm install -g svgicon-fontello-cli
   ```

2. Choose your desired icon or upload your icon from/to [icomoon](icomoon.io/app/).

3. Generate webfont and download (you will get `icomoon.zip`).

4. Unzip.

5. Optimize (again) icons by uploading them to Fontello:

   ```bash
   cd icomoon/fonts
   svgicon-fontello icomoon.svg
   ```

5. Copy & paste `.svg` file to `vj4/ui/misc/icons` that extracted from the above utility.