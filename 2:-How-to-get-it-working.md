1. First we create a directory on the server for the Markdown files. I created mine here:

   ```
   /public_html/tests/zero-md-markdown-files/
   ```

   <img src="https://greycells.net/images/screenshots/guides/markdown-files-on-server3.png" width="600">

   You will probably not want to have a **test** folder in there, but I was ... well, testing so :)
   
   

2. We then create a **text input** field in ExpressionEngine to hold the filename of the markdown file you want to show. I called my field **markdown_filename**.
   
   

   <img src="https://greycells.net/images/screenshots/guides/ee-all-fields2.png" width="600">

   

   Note that I can now delete the **Body** (this is an old field that should have been deleted anyway), **Body (markdown)** and **Slug** fields from my site, as all that will now be pulled from the markdown files. Awesome :)

3. Next call the **zero-md.min.js** script, from within the **head** tags, on the ExpressionEngine template you want to use the markdown files:

   ```
   <head>
     <script type="module" src="https://cdn.jsdelivr.net/gh/zerodevx/zero-md@2/dist/zero-md.min.js"></script>
   </head>
   ```

   I chose to use the CDN version of the script, but you can also download it and host it yourself (see the [links page](https://github.com/tboelskifte/markdown-and-expressionengine/wiki/3:-Links-&-Further-Info)).

    

4. And finally on the same template, we'll call Zero-MD to pull in the content. Add the **path** to the markdown files from step 1, and the **field name** from step 2, like so:

   ```
   <zero-md src="/tests/zero-md-markdown-files/{markdown_filename}"></zero-md>
   ```



   <img src="https://greycells.net/images/screenshots/guides/ee-code-example.png" width="800">



And boom, the markdown will now be pulled from the server and shown as normal HTML on your ExpressionEngine site! It's all handled by creating entries in ExpressionEngine and just adding the filename you want to show.

**And best of all**: Every time you make a change to a markdown file, it's reflected on the live site instantly!



### Editing the Markdown files

I use [Typora](https://typora.io) to edit my markdown, and it can't open files from FTP/SFTP/SSH or the like. So I just use my FTP-client [Transmit](https://panic.com/transmit/) to open the files, which in turn opens Typora, and I can edit the files and the site updates when I hit save from within Typora. 

This works great, but I'm considering installing something like [Mountain Duck](https://mountainduck.io) that will show the server filesystem as a normal disk in macOS and Windows.

However, the best way would still be a native ExpressionEngine add-on for this, see below...



### Future Improvements:

- First of all, having this baked into ExpressionEngine, or as a native add-on, would be just sweet. Especially for those who are not comfortable with accessing servers or adding code to templates. An open-source GitHub project with EE devs creating such an add-on, would be a great gift to the ExpressionEngine community!
- It would be cool to have the Markdown files in your Dropbox, and then have Zero-MD (or the add-on mentioned above) pull them from there. That way you would not have to open the markdown files via FTP/SFTP or similar to edit them, you would just work on your regular filesystem.