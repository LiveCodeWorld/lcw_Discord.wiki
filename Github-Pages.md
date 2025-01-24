Here we learn how Github Pages works. We understand that it deploys the main branch to a url that looks like:

* https://livecodeworld.github.io/lcw_Discord/

# Themes
To keep things as minimal as possible we choose initially not to have a theme. But when or if we wish [we can add one](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll). For more information and options check out the tutorial on:

* https://pages.github.com/

# Custom Domain
We will also learn how to add a custom domain which gives us independnece - allowing us to move the entire site to another form of hosting when it is mature.

# Go url...
Stacks placed in this repository are publically served via https. This means that you can open them using:

`go to stack url "https://livecodeworld.github.io/lcw_Discord/guide_Test.livecode"`

This raw link works:

'go to stack "go to stack url "https://github.com/LiveCodeWorld/lcw_Discord/raw/refs/heads/main/guide_Test.livecode"`

or:

`go to stack url "https://livecodeworld.github.io/lcw_Discord/test.livecodescript"`

`put url "https://livecodeworld.github.io/lcw_Discord/WIS_TileGameLib.livecodescript"`

# Security
We aim to expose this functionality as a controlled handler in the [[StackRunner]] in order to add a layer of safety. Our handler should only allow the user to open stacks served from this repository, and we should provide checking and sanitizing of code together with audits and digital signatures to provide as much security as we are able.

We start with the following practice:

1. Let's allow someone to see exactly what is happening by exploring the site and code in a web browser
1. Let's empower the [[StackRunner]] to read these same web pages - but when it encounters a script only stack - open the stack
1. Let's only use script only stacks
1. Let's only use relative links
1. Let's explore adding more security, but start with this transparency

