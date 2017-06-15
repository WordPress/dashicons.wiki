Dashicons uses [Grunt] (a href="https://gruntjs.com/) to build the font and SVG sprites. Below are instructions on how to install and run Grunt.

## Installing Node Package Manager

To get up and running with Grunt, you'll want to ensure that you have [Node Package Manager](https://github.com/nodejs/node/wiki) installed globally on your system (npm).

## Building / Installing

The next steps to get up and running are platform specific. Once all steps for your platform are complete, you can type `npm run build` on the commandline to generate the minified SVG files and sprite.

### Mac

Start by installing <a href="https://brew.sh/">Brew</a>. You may need to use `sudo` for `brew`, depending on your setup.

Then on the commandline:

```
brew install ttfautohint fontforge --with-python
npm install
```

### Linux

On the commandline:

```
sudo apt-get install fontforge ttfautohint
npm install
```

### Windows

On the commandline:

```
npm install
```

Then [install `ttfautohint`](http://www.freetype.org/ttfautohint/#download) (optional).

Then install `fontforge`.
* Download and install [fontforge](http://fontforge.github.io/en-US/downloads/windows/).
* Add `C:\Program Files (x86)\FontForgeBuilds\bin` to your `PATH` environment variable.

## Adding an icon

Once you're installed, to add an icon, save an SVG in the `svg` folder, then run the `npm run build` command on the commandline.
