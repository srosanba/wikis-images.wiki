Testing various ways of including images in wikis.

## Relative URL of image stored inside a wiki

### Cloned repository

This is what the wiki repository looks like on my local drive.

[[img/cloned_repo.png]]

### Double-braces syntax

This syntax *does* work. But there's no alt text.

```
[[img/iris_by_datavalues.png]]
```

[[img/iris_by_datavalues.png]]

### Alt text fail

This syntax *does not* work. Turns out that the URL for images saved in wikis is not what you'd expect.

```
![relative url](img/iris_by_datavalues.png)
```

![relative url](img/iris_by_datavalues.png)

### Alt text success

This syntax *does* work. Details found [here](https://help.github.com/articles/adding-images-to-wikis/).

```
[[img/iris_by_datavalues.png|alt=relative url]]
```

[[img/iris_by_datavalues.png|alt=relative url]]

## GOTCHA!!!

The exact opposite is true in the Atom editor. The "alt text fail" version previews properly in Atom, but neither "double-braces" nor "alt text success" previews properly in Atom.
