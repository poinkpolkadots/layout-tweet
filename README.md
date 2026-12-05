# Tweet-Style Layout Built on Hugo

![home page](/Screenshot%202026-12-05%20at%2012.51.54%E2%80%AFPM.png)
![tags page](/Screenshot%202026-12-05%20at%2012.52.42%E2%80%AFPM.png)
![archive page](/Screenshot%202026-12-05%20at%2012.52.33%E2%80%AFPM.png)

# How to use this theme
If you clone this repository, the theme is already configured. There are some example pages you can see if you have hugo serve the website, but you can delete these (everything in content/posts, but don't delete posts).
There are also some videos and pictures in static, but you can delete these.

## To add a new post
run
``` hugo new posts/POSTNAME ```
This will create a .md file in posts/POSTNAME, where you should write your content. Your post will be written in [Markdown](https://www.markdownguide.org/). The frontmatter will automatically be created, so you can put your tags and other information there (the pre-populated example posts have example frontmatter). Make sure to remove the ``` draft: true ``` line from your frontmatter, or else the post won't be displayed when the site is run.

## Customization
If you want to customize the styling of theme, the CSS file is in /themes/static/css/style.css. More features to easily configure style settings may come soon.
In /hugo.toml, the configuration for the site is detailed. Make sure to read the comments to understand what all the settings do.
