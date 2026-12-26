# Imge

Imge is a small set of SVG icons for the Linux desktop: blue folders in a light and a dark version, and icons for a few applications. *Imge* is Turkish for a picture in the mind: something imagined or longed for.

## Folders

32 icons, drawn on the folder of Ubuntu's Yaru theme. The file names start with `folder-`, for example `folder-music.svg`, except for `folder.svg`, `user-desktop.svg` and `user-home.svg`.

**Light:** [`icons/places/ratio/light`](icons/places/ratio/light)

![The light folder icons with their names](assets/places-light.png)

**Dark:** [`icons/places/ratio/dark`](icons/places/ratio/dark)

![The dark folder icons with their names](assets/places-dark.png)

## Applications

Apple Music, Ente Auth, Home Assistant, Proton Mail, Proton Pass, Protontricks, Proton VPN, Swayimg, VeraCrypt, Vesktop and WhatsApp, in [`icons/applications`](icons/applications).

## Use

The repository holds the icons, not a finished theme. To make one from the dark folders, run this in a copy of the repository:

```sh
theme=~/.local/share/icons/Imge-Dark
mkdir -p "$theme/apps" "$theme/places"
cp icons/applications/*.svg "$theme/apps/"
cp icons/places/ratio/dark/*.svg "$theme/places/"

cat > "$theme/index.theme" <<EOF
[Icon Theme]
Name=Imge-Dark
Comment=Imge icons
Inherits=Adwaita,hicolor
Directories=apps,places

[apps]
Size=48
MinSize=16
MaxSize=256
Type=Scalable
Context=Applications

[places]
Size=48
MinSize=16
MaxSize=256
Type=Scalable
Context=Places
EOF
```

Then choose `Imge-Dark` as the icon theme of your desktop. Icons that Imge does not have come from the themes in `Inherits`.

Desktops use names such as `folder-music` by themselves. Others, such as `folder-projects`, have to be assigned to a folder, for example in GNOME Files:

```sh
gio set ~/Projects metadata::custom-icon-name folder-projects
```

## Sources and licenses

- **Folders:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), except for the Obsidian, OpenAI and Claude marks. The folder comes from [Yaru](https://github.com/ubuntu/yaru), most symbols from [Hugeicons](https://github.com/hugeicons/hugeicons) (MIT), and the snowflake from [NixOS](https://github.com/NixOS/nixos-artwork) (CC BY). Details and colors are in [`sources.txt`](icons/places/ratio/sources.txt).
- **Applications:** the logos belong to their owners and are not covered by the license above. Where each one comes from is listed in [`sources.txt`](icons/applications/sources.txt).

Imge is not affiliated with any of these projects or companies.
