

## [Node.js](https://nodejs.org/en/) / npm


_npm is distributed with Node.js- which means that when you download Node.js, you automatically get npm installed on your computer._



## Autoprefixer
[Autoprefixer](https://github.com/postcss/autoprefixer) is the PostCSS plugin to parse CSS and add vendor prefixes to CSS rules using values from [Can I Use](https://caniuse.com). 

### Usage:

```
npx postcss --use autoprefixer -r --no-map our-work/css/style.css

```

## CSScomb
[CSScomb](http://csscomb.com) — sorting properties in a specific order that can be [configurated](https://github.com/csscomb/csscomb.js/blob/dev/doc/options.md#sort-order-fallback)


[Config file](https://github.com/maxdmitriev/hello-world/blob/master/_.csscomb.json), to be placed into: 
```
/Users/username/.csscomb.json
```

### Usage:
```
csscomb css/style.css
```

## HTML, CSS, JS File Formatting
```
sudo npm -g install js-beautify
```
### Usage:

```
js-beautify -r
```


## Command Line Aliases


Aliases/shortcuts for Autoprefixer and CSScomb commands:
````
alias ap="npx postcss --use autoprefixer -r --no-map"

alias comb="csscomb"
````

To be set in a file that’s read when you open Terminal:
````
~/.bash_profile
````

[.bash_profile](https://github.com/maxdmitriev/hello-world/blob/master/_.bash_profile) example



