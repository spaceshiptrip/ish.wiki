# Install zsh

Make sure to install `zsh-vcs` which fixes the `spaceship` theme error:
```
theme_precmd:1: vcs_info: function definition file not found
```

Update the index of available packages:
```
apk update
```
Install zsh-vcs apk package:
```
apk add --upgrade zsh-vcs
```

# Install nerd-font
```
apk add nerd-font
```