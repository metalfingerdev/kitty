# kitty

One `kitty.conf`: JetBrains Mono (install it yourself outside NixOS), ligatures split under the cursor, and kitty's bundled Symbols Nerd Font Mono as the icon fallback, so no patched font is needed.

Normally deployed as a flake input (`flake = false`) by
[nixos-dotfiles](https://github.com/metalfingerdev/nixos-dotfiles), which links it read-only to
`~/.config/kitty` ([docs/dotfiles.md](https://github.com/metalfingerdev/nixos-dotfiles/blob/main/docs/dotfiles.md)).

## Without NixOS

Clone it into the XDG config dir, or clone elsewhere and symlink it (or copy the files):

```sh
git clone https://github.com/metalfingerdev/kitty.git "${XDG_CONFIG_HOME:-$HOME/.config}/kitty"
# or: ln -s ~/src/kitty "${XDG_CONFIG_HOME:-$HOME/.config}/kitty"
```
