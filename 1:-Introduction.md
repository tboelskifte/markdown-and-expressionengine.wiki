I asked the following [question](https://expressionengine.com/forums/topic/252997/import-markdown-files-as-entries-from-the-server) on the ExpressionEngine Forums a few months ago:

> Hi all,
>
> I'm writing a lot of ExpressionEngine related guides and content at the moment in Typora (a great markdown editor). Right now I have to copy/paste the text from Typora, into EE entries with a markdown formatted textarea field, and then publish.
>
> This works great, but also means that, in order to only have one version of the text, any changes will have to be made in Typora first, and then copied over to EE — even small typo-fixes and such.
>
> Is there any way I could have the markdown files on the server, and have them auto-update the entries? Exactly like Templates work, where you first create a template in EE, it's then available on the server as a file, and any changes made to this file is reflected on the site when you save.
>
> Does such a system exist already? If not, perhaps an add-on could be made, or it could be a feature of ExpressionEngine in the future?

Read the rest of my post and the replies, [on the ExpressionEngine Forums here...](https://expressionengine.com/forums/topic/252997/import-markdown-files-as-entries-from-the-server)

The general consensus was that this was a great idea, but no add-on with such functionality existed at the moment.

In the following months I thought about this a lot, and since I'm a web-developer and not a coder (not enough of a coder anyway) I couldn't create an add-on myself. But some solution had to exist to make this possible — and it did!

After a lot of trial and error, I've found the following solution that works pretty well, after you set it up. You can read all about it, [in the wiki here...](https://github.com/tboelskifte/markdown-and-expressionengine/wiki)



## What we'll do:

- We first create a directory on our server, to hold the Markdown files. We can then open them from there, in our markdown editor, and edit them all we want. When we save, the changes will be reflected on our site immediately. 
- Then we'll create a field in ExpressionEngine, to hold the filename of the Markdown file. This way we associate each file with entries in ExpressionEngine.
- And finally we'll use [Zero-MD](https://zerodevx.github.io/zero-md/) to pull the Markdown from the file into our ExpressionEngine Template, as normal HTML.

As you can imagine, the whole thing came together when I discovered Zero-MD. This is a really cool project from Jason Lee (*zerodevx* on [GitHub](https://github.com/zerodevx)) that he describes as: 

> Ridiculously simple zero-config markdown displayer

Click on [**How to get it working**](https://github.com/tboelskifte/markdown-and-expressionengine/wiki/2:-How-to-get-it-working) in the sidebar to get started.