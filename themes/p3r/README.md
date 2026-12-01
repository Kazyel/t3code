# P3R Blue

A T3 Code theme in the style of Persona 3 Reload menus: angled plates with offset back plates, slanted tags,
red selection, and an underwater blue palette. Every ornament is original CSS or an inline SVG.

## Install

```sh
t3 theme set themes/p3r/p3r.json --id p3r
```

## Wallpaper

The animated window art is not in this repository. The theme shows whatever image sits beside the theme file at
`<T3CODE_HOME>/userdata/themes/p3r.webp` (JPEG, PNG or WebP, up to 16 MB). The look was tuned against an animated
Makoto Yuki wallpaper, converted from a 3840×2160, 30 fps MP4 with:

```sh
ffmpeg -i wallpaper.mp4 -vf "scale=1920:-2:flags=lanczos" -loop 0 \
  -c:v libwebp -preset drawing -q:v 66 -compression_level 5 -an \
  "$T3CODE_HOME/userdata/themes/p3r.webp"
```

Without a wallpaper the window falls back to a flat blue.
