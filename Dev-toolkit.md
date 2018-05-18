### Dev toolkit

# Node.js / npm

npm is distributed with Node.js- which means that when you download Node.js, you automatically get npm installed on your computer.

# Autoprefixer

Autoprefixer is the PostCSS plugin to parse CSS and add vendor prefixes to CSS rules using values from Can I Use.

Usage:

`autoprefixer-cli css/style.css autoprefixer-cli seems out-of-date or deprecated`

`autoprefixer-cli -h`

`npx postcss --use autoprefixer -r --no-map our-work/css/style.css`

# CSScomb

CSScomb — sorting properties in a specific order that can be configurated

`.csscomb.json` – configuration file, to be placed into:

`/Users/username/.csscomb.json`
Usage:

`csscomb css/style.css`

# Command Line Aliases

Aliases/shortcuts for Autoprefixer and CSScomb commands:

`alias ap="npx postcss --use autoprefixer -r --no-map"`

`alias comb="csscomb"`
To be set in a file that’s read when you open Terminal:

`~/.bash_profile`