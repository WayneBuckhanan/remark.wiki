You can use Remark with [Jekyll](http://jekyllrb.com) quite easily.

Create an html file (has to end in .html for it to be rendered correctly by Jekyll) (the file in this example is default-presentation.html) containing your presentation.

    ---
    layout: presentation
    title: Default Presentation
    permalink: /default-presentation/
    ---
    
    # My Awesome Presentation
    
    ---
    
    # Agenda

    1. Introduction
    2. Deep-dive
    3. ...
    
    [NOTE]: Note that you need active internet connection to access remark.js script file
    
    ---
    
    # Introduction
    
    Hello world!

And then make a layout for the presentation in `_layouts` (here named presentation.html):

    <!DOCTYPE html>
    <html>
      <head>
        <meta charset="utf-8">
        <title>{{ page.title | strip_html }}</title>
        <style>
          @import url(https://fonts.googleapis.com/css?family=Yanone+Kaffeesatz);
          @import url(https://fonts.googleapis.com/css?family=Droid+Serif:400,700,400italic);
          @import url(https://fonts.googleapis.com/css?family=Ubuntu+Mono:400,700,400italic);

          body { font-family: 'Droid Serif'; }
          h1, h2, h3 {
            font-family: 'Yanone Kaffeesatz';
            font-weight: normal;
          }
          .remark-code, .remark-inline-code { font-family: 'Ubuntu Mono'; }
        </style>
      </head>
      <body>
        <textarea id="source">
    {{ content }}
        </textarea>
        <script src="https://gnab.github.io/remark/downloads/remark-latest.min.js" type="text/javascript">
        </script>
        <script type="text/javascript">
          var slideshow = remark.create({navigation: {scroll: false,}});
        </script>
      </body>
    </html>

Run `jekyll serve` or `jekyll build` and you're good to go!