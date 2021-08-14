Since 1.7.0, ranger supports video previews. More generally, you can define rules in the `scope.sh` configuration file to convert any file type into an image. The image is then displayed as a preview using the configured `preview_images_method` (see [Image Previews](https://github.com/ranger/ranger/wiki/Image-Previews)).

Video previews are disabled by default. To turn them on:

1. Make sure that displaying previews for images works, according to [Image Previews](https://github.com/ranger/ranger/wiki/Image-Previews)
2. Install [`ffmpegthumbnailer`](https://github.com/dirkvdb/ffmpegthumbnailer), [`ffmpeg`](https://ffmpeg.org), or both. `ffmpegthumbnailer` gets a frame 10% into the video, so it will work on any video. `ffmpeg` gets the embedded thumbnail, but not all videos have it.
3. Get a recent `scope.sh` config file, e.g. by typing `ranger --copy-config=scope`.
4. Uncomment the video rules you want to use in `scope.sh`, inside the `handle_image` function (search for `ffmpeg` if you can't find it).
5. Get an `rc.conf` (`ranger --copy-config=rc`) and change the line with `set preview_script` to point to your custom `scope.sh`.

Done!