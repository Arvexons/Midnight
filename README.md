# Midnight Starfield 4K

OLED black (#000000), blue accents (#559BFF), a full-window photographic starfield and translucent main panels.

The user-supplied 1024 x 1536 image is upscaled to 2560 x 3840 with Lanczos resampling. The original composition is preserved; this is not native higher-resolution photography.

## Android Spicetify (Morphe patches)
The official Android patch supports backgrounds from community Marketplace themes when their user.css or scripts identify an image. This theme explicitly sets background-image: url("assets/midnight-starfield.jpg") in user.css. The repository-relative asset is shipped at that exact path. It is intentionally not a preview-only image.

Upload this ZIP's extracted contents to the root of a public GitHub repository with the topic spicetify-themes (only if you have redistribution rights to the supplied image). Refresh Marketplace after discovery, search Midnight Starfield 4K and select OLED Blue. Turn Blur background image off for sharp stars. Android's paste-theme form is documented as a color importer, not a ZIP importer; do not paste only color.ini if you want the wallpaper. The ZIP has not been published, and Android rendering has not been device-tested.

## Desktop Spicetify
Extract the ZIP contents to a folder named Midnight-Starfield-4K inside Spicetify Themes (%APPDATA%/spicetify/Themes on Windows; ~/.config/spicetify/Themes on macOS/Linux). Run:

    spicetify config current_theme Midnight-Starfield-4K color_scheme "OLED Blue" inject_css 1 replace_colors 1 overwrite_assets 1
    spicetify apply

The duplicate nested asset is intentional: desktop Spicetify copies the contents of the theme's assets directory into xpui. This preserves the same CSS URL on desktop and in the repository. The photo fills the viewport with center cropping. No JavaScript is included.

Documentation:
https://github.com/spicetify/morphe-patches
https://spicetify.app/docs/development/themes
https://github.com/spicetify/marketplace/wiki/Publishing-to-Marketplace
