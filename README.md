# kitty

One `kitty.conf`. It uses JetBrains Mono (install it yourself outside NixOS) and splits ligatures under the cursor. Icons fall back to kitty's bundled Symbols Nerd Font Mono, so you don't need a patched font.

Normally deployed as a flake input (`flake = false`) by
[nixos-dotfiles](https://github.com/metalfingerdev/nixos-dotfiles), which links it read-only to
`~/.config/kitty` ([docs/dotfiles.md](https://github.com/metalfingerdev/nixos-dotfiles/blob/main/docs/dotfiles.md)).

## Without NixOS

Clone it into the XDG config dir, or clone it elsewhere and symlink or copy it:

```sh
git clone https://github.com/metalfingerdev/kitty.git "${XDG_CONFIG_HOME:-$HOME/.config}/kitty"
# or: ln -s ~/src/kitty "${XDG_CONFIG_HOME:-$HOME/.config}/kitty"
```
