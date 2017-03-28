Testing various ways of including images in wikis.

## Relative URL of image stored inside a wiki

### Cloned repository

This is a screen shot of what *this* wiki's repository looks like on my local drive. This screen shot makes it look like the images are stored one level down from the wiki's markdown file.

<kbd>[[img/cloned_repo.png]]</kbd>

### Double-braces syntax

This syntax *does* work. 

```
[[img/iris_by_datavalues.png]]
```

[[img/iris_by_datavalues.png]]

But there's no alt text.

### Alt text fail

This syntax *does not* work. 

```
![relative url](img/iris_by_datavalues.png)
```

![relative url](img/iris_by_datavalues.png)

Turns out that the URL for images saved in wikis is not what you'd expect. If you right-click on the image and select "Copy Image Location" you get this:

* https://github.com/srosanba/wikis-images/wiki/img/iris_by_datavalues.png

This is exactly where the cloned repository leads you to believe your image is stored. 
**However**, upon pasting this location in the address bar you are immediately redirected to this:

* https://raw.githubusercontent.com/wiki/srosanba/wikis-images/img/iris_by_datavalues.png

So, something funky is going on in the background. 

### Alt text success

This syntax *does* work. 

```
[[img/iris_by_datavalues.png|alt=relative url]]
```

[[img/iris_by_datavalues.png|alt=relative url]]

"Documentation" found [here](https://help.github.com/articles/adding-images-to-wikis/).

## GOTCHA!!!

The exact opposite is true in the Atom editor. The "alt text fail" version previews properly in Atom, but neither "double-braces" nor "alt text success" previews properly in Atom.
