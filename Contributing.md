## Building

### Prerequisites

Building remark requires you to have the following software installed:
  * [`git`](http://git-scm.com/)
  * [`node`](http://nodejs.org/) (and `npm`, which is included in recent node versions)

### Downloading source and installing dependencies

In addition to cloning the remark repository, it's git sub modules and node package dependencies must be installed as well:

```sh
git clone https://github.com/gnab/remark.git
cd remark
git submodule update --init --recursive
npm install
```

### Building remark

To build remark, there's one final command to execute:

```sh
node make
```

This will trigger the `all` target in the Makefile-like [make.js](https://github.com/gnab/remark/blob/master/make.js) file producing _out/remark.js_ and the minified _out/remark.min.js_.

The `all` target comprises the targets `lint`, `test`, `bundle` and `minify`, any of which can be run individually by issuing `node make <target>`.

### Building remark highlighter

In addition to building remark itself, there's an additional `highlighter` target that will bundle [Highlight.js](http://softwaremaniacs.org/soft/highlight/en/) into the [src/remark/highlighter.js](https://github.com/gnab/remark/blob/master/src/remark/highlighter.js) file.

```sh
node make highlighter
```

This will bundle [Highlight.js](http://softwaremaniacs.org/soft/highlight/en/) itself, its styles (with a few exceptions), and the languages specified in the [package.json](https://github.com/gnab/remark/blob/master/package.json) file:

```json
{
  ...
  "config": {
    "highlighter": {
       "languages": [
         "javascript",
         "ruby",
         ...
       ]
    }
  }
}
```

#### Excluding highlighter from build

By setting the `config.highlighter` property to `false`, an empty highlighter skeleton will be inserted instead of Highlight.js when triggering the `highlighter` target, effectively causing Highlight.js to be excluded from the build:

```json
{
  ...
  "config": {
    "highlighter": false
  }
}
```

If you will be using remark without any code that needs to be syntax highlighted, this lets you build a light-weight version (remark.min.js ~62 kB).

Specifically, make sure you download at least commit **3adfe3d9f0dbbc123d65b7a5e421526814424a1e** or later (check like so)

    $ git log
    commit 3adfe3d9f0dbbc123d65b7a5e421526814424a1e
    Author: Ole Petter Bang <olepbang@gmail.com>
    Date:   Tue Oct 25 22:00:46 2016 +0000

        #379: Enable excluding highlight.js from build.

Then add `"config" : { "highlighter": false }` to **package.json** as shown above. Then run the following commands

    $ node make highlighter
    $ node make lint
    $ node make build
    $ node make minify

This will build a minified version of remark.min.js around 62 KB.

**Note: ** If you intend to use an external highlighter or some other code coloring library in your slideshow, make sure you include the library and its css in the webpage and use the following to start the slideshow

	window.onload = function() {
		var slideshow = remark.create({
                … options …
		});

                // highlight any code in the current slide
		slideshow.on('showSlide', function (slide) {
			hljs.initHighlighting();
		});
	}
