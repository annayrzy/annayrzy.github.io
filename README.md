# Academic website

Built with Hugo and the Beautiful Hugo theme. Every change saved to `main` is published automatically.

| To change | Edit |
| --- | --- |
| Name, line under it, menu, footer icons | `hugo.yaml` |
| Home page | `content/_index.md` |
| Publications | `content/research.md` |
| Photos at the top and their captions | photos in `static/images/photos/`, listed in `hugo.yaml` |
| CV | replace the file in Dropbox, or change the `cv` link in `hugo.yaml` |
| Colours and spacing | `assets/css/custom.css` |

You can edit these files on github.com with the pencil button. To preview on your computer, install Hugo and run `hugo server`.

## Adding a paper

Copy this into `content/research.md` under the right heading. `link` and `info` are optional.

```
{{< paper title="Title" link="https://doi.org/..." info="with Coauthor. Year. *Journal*" >}}
Abstract goes here.
{{< /paper >}}
```
