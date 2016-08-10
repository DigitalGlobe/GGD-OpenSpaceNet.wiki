[Gimli](https://github.com/walle/gimli) is a GitHub-flavored Markdown to PDF converter.

To install on Ubuntu:
```
sudo apt-get install ruby-dev libz-dev
sudo gem install gimli
```

To run Gimli:
```
gimli -f REFERENCE.md -w '--footer-right "[page] of [toPage]"'
```

To force a line break in the output PDF:

```html
<div style="page-break-after: always;"></div>
```