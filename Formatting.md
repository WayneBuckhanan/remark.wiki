## Alignment

### Whole-slide text alignment

The [[class|Markdown#class]] slide property lets you assign CSS classes to a slide, and remark comes with a set of classes for setting horizontal and vertical text alignment:

```markdown
class: middle, center

# Centered vertically and horizontally
```

The classes available for _vertically_ aligning text are:
* `top` (default)
* `middle`
* `bottom`

The classes available for _horizontally_ aligning text are:

* `left` (default)
* `center`
* `right`

### Text block alignment

[[Content classes|Markdown#content-classes]] let you assign CSS classes to a text block, and remark comes with a set of classes for setting horizontal text alignment:

```markdown
# Text alignment

.left[Left-aligned text]

.center[Centered text]

.right[Right-aligned text]
```

The classes available for _horizontally_ aligning text are:

* `left` (default)
* `center`
* `right`

## Images

### Regular images

Regular images are inserted using normal Markdown [image syntax](http://daringfireball.net/projects/markdown/syntax#img), and are treated like regular content that can be placed inside [[content classes|Markdown#content-classes]], e.g. to be [[aligned|Formatting#text-block-alignment]]:

```markdown
# Images

.right[![Right-aligned image](https://images-na.ssl-images-amazon.com/images/G/01/img15/pet-products/small-tiles/23695_pets_vertical_store_dogs_small_tile_8._CB312176604_.jpg)]
```

### Background images

The [[background-image|Markdown#background-image]] slide property lets you set the [background-image](http://www.w3schools.com/cssref/pr_background-image.asp) CSS property for the slide:

```markdown
background-image: url(image.jpg)

# Slide with background image
```

The background image will by default be centered both horizontally and vertically on the slide, and scaled down to fit if it is larger than the slide.

## Video

There are multiple ways to include embedded video within a Remark presentation. Embed code from YouTube or others sites work as is:

```html
class: middle, center

<iframe width="560" height="315" src="https://www.youtube.com/embed/5eLcHJLDlI8" frameborder="0" allow="encrypted-media" allowfullscreen></iframe>

### Video example from YouTube
```

HTML5 code also works as a way to embed files from the `assets` folder (or elsewhere).

```html
class: middle, center

<video width="560" height="420" controls>
    <source src="{{ site.baseurl }}/assets/video_example.mp4" type="video/mp4">
</video>

### iframe video test
```

Use the `autoplay` function within the video tag to enable autoplay: `<video width="560" height="420" controls autoplay>`.
