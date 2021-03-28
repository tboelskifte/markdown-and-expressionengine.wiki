# Introduction

I'm writing a lot of ExpressionEngine related guides and content at the moment in Typora (a great markdown editor). This means I have to copy/paste the body text from Typora, into a new EE entry with a markdown formatted textarea field.

This works great, but also means that any changes will have to be made in Typora first, and then copied over — even small typo-fixes and such.

What if there was a way I could have the markdown files on the server, and when making changes have them auto-update the entries? Exactly like Templates work in ExpressionEngine, where you first create a template, it's then available on the server as a file, and any changes made to this file is reflected on the site when you save.

Well, after a lot of trial and error, I've found the following solution that works pretty well, after you set it up. You can read all about it, in this wiki!


## What you'll need:
- First we'll create a directory on our server, where we'll place the Markdown files.
- Then we'll create a field in ExpressionEngine to hold the filename (or path) of the Markdown file.
- And finally we'll use [Zero-MD](https://zerodevx.github.io/zero-md/) to pull the Markdown from the file into our ExpressionEngine Template, as normal HTML.

As you can imagine, the whole thing came together when I discovered Zero-MD. This is a really cool project from Jason Lee (*zerodevx* on [GitHub](https://github.com/zerodevx)) that he describes as: 

> Ridiculously simple zero-config markdown displayer

Click on **How to get it working** in the sidebar, to get started.
