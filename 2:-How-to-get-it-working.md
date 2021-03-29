1. First we create a directory on the server for the Markdown files. I created mine here:

   ```
   /public_html/tests/zero-md-markdown-files/
   ```

   <img src="https://greycells.net/images/screenshots/guides/markdown-files-on-server3.png" width="600">

   You will probably not want to have a **test** folder in there, but I was ... well, testing, so :)
   
   

2. We then create a **text input** field in ExpressionEngine to hold the filename of the markdown file you want to show. I called my field **markdown_filename**.
   
   

   <img src="https://greycells.net/images/screenshots/guides/ee-all-fields2.png" width="600">

   

   Note that I can now delete the **Body** (this is an old field that should have been deleted anyway), **Body (markdown)** and **Slug** fields from my site, as all that will now be pulled from the markdown files. Awesome :)

3. Next call the **zero-md.min.js** script from within the **head** tags, on the ExpressionEngine template you want to use the markdown files:

   ```
   <head>
     <script type="module" src="https://cdn.jsdelivr.net/gh/zerodevx/zero-md@2/dist/zero-md.min.js"></script>
   </head>
   ```

   I chose to use the CDN version of the script, but you can also download it and host it yourself (see the [links page](https://github.com/tboelskifte/markdown-and-expressionengine/wiki/3:-Links-&-Further-Info) for further info on Zero-MD).

    

4. And finally on the same template, we'll call Zero-MD to pull in the content. Add the **path** to the markdown files from step 1, and the **field name** from step 2, like so:

   ```
   <zero-md src="/tests/zero-md-markdown-files/{markdown_filename}"></zero-md>
   ```



   <img src="https://greycells.net/images/screenshots/guides/ee-code-example.png" width="800">



And boom, the markdown will now be pulled from the server and shown as normal HTML on your ExpressionEngine site! It's all handled by creating entries in ExpressionEngine, and just adding the filename you want to show, to those entries.

By having the markdown files associated with entries, everything you can normally do with channel entries, is still available to you.

**And best of all**: Every time you make a change to a markdown file, it's reflected on the live site instantly!



### Editing the Markdown files

I use [Typora](https://typora.io) on macOS to edit my markdown, however this can't directly open files from FTP/SFTP/SSH or the like. So I just use [Transmit](https://panic.com/transmit/) to open the files over SFTP, which in turn opens Typora. I can then edit the files, and have the site update when I hit save from within Typora. 

This works great, but I'm considering installing something like [Mountain Duck](https://mountainduck.io) that will show the server filesystem as a normal disk in macOS and Windows. I think it uses FUSE to do this, so there are many other options like it. I've had issues with this sort of thing in the past, but perhaps I'll give it a second shot.

However, the best way would still be a native ExpressionEngine add-on for this, see below...



### What's next?

If you take a look at the [links](https://github.com/tboelskifte/markdown-and-expressionengine/wiki/3:-Links-&-Further-Info) section, it's clear that Zero-MD has many more possibilities, and I haven't had time to dig into those yet. But that's next, and I will document what I find — if it's useful — here on the wiki.

For example, there is a lot to do when it comes to CSS and styling the output from Zero-MD. But I had to do the same work back when I copied the content from Typora to a markdown-field in ExpressionEngine, so it can surely be done. Zero-MD has great and detailed documentation — more info in the [links](https://github.com/tboelskifte/markdown-and-expressionengine/wiki/3:-Links-&-Further-Info) section.

If you find other and better ways of doing this, please do share! I'm not a big GitHub user, but I suppose there are ways others can comment on this project, and I'll make sure to enable them ASAP (if they're not already). Not an experienced GitHub user for sure, heh ;-)



### Future improvements:

- First of all, having this baked into ExpressionEngine, or as a native add-on, would just be sweet. Especially for those who are not comfortable setting things up as shown above.
- If it won't be part of ExpressionEngine, then an open-source GitHub project for such an add-on, would be a great gift to the ExpressionEngine community! And I'd love to help anyway I can.



- It would be cool to have the Markdown files in your Dropbox, and then have Zero-MD (or the add-on mentioned above) pull them from there. That way you would not have to open the markdown files via FTP/SFTP or similar to edit them, you would just work on your regular filesystem. 
  - This would also avoid using something like Mountain Duck (see above) or FUSE, and having had issues with this sort of thing in the past, I'd be more comfortable with Dropbox.
  - And as an added bonus, even a free Dropbox account would be able to hold tons and tons of markdown files!