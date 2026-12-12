# HtmlCbz
A html/js in-browser .cbz comic/manga file viewer<br>
I originally created it for to use on a chromebook, dodgeing school blacklists, but now I use it for fun.<br>
If you encounter an error or bug, please report it!

## Options For Viewing
- Go to [https://htmlcbz.pages.dev/](https://htmlcbz.pages.dev/)
- Go to [https://maxadams0.github.io/HtmlCbz](https://maxadams0.github.io/HtmlCbz)
- Run it through browser ( just open index.html )
- By using the Google Docs feature 'Apps Script' ( follow instructions below )

## How to create Google Docs deployment using Apps Script
1. Create a new doc
2. Go to `Extensions -> Apps Script` (it will open a new tab)
3. Under the `Files` section, there should be a `Code.gs` file
4. Make another file named `Index.html` (case sensitive)
5. In Github copy/paste the contents of `Code.gs` and `Index.html` into the files you made in Apps Script
6. Go back to the Google Doc and refresh
7. A new menu tab should appear called `Cbz Reader`, which means you're good to go. Happy reading!

## Planned Features
- ZIP64 support
- Custom css styles
- Preference menu / different viewing options (L/R, scroll, 1 page at a time...)
