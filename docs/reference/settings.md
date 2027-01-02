# Settings

None of the settings is required. All are read from the project's settings.

## `PAGE_TOURS_CLASSES`

A dictionary from a part to a string of class names. Each class is added to that part of every tour, set of hints and checklist, after the part's own class `page-tour-<part>`.

| Part | What it is |
|---|---|
| `box` | The popover. |
| `title` | A step's title. |
| `text` | A step's description. |
| `progress` | The progress text. |
| `previous` | The previous button. |
| `next` | The next button. |
| `done` | The button on the last step. |
| `close` | The close button. |
| `highlight` | The highlight round the element a step points at. |
| `beacon` | A hint's beacon. |
| `launcher` | A checklist's launcher. |
| `item` | One item of a checklist. |

```python
PAGE_TOURS_CLASSES = {"box": "rounded-box shadow-xl", "next": "btn btn-primary"}
```

An installed app can declare `page_tour_classes` on its `AppConfig`, in the same shape. The project's setting wins over an app's, and apps are read in the order they are installed. An empty string adds no classes. See [Styling tours](../developer/styling-tours.md).

## `PAGE_TOURS_OVERRIDES`

A dictionary from the name of a tour, a set of hints or a checklist to the dotted path of a replacement of the same class, or to `None` to turn it off. The replacement plays under the name of the declaration it replaces. An entry that is not a string or `None`, cannot be imported or is not the same class raises `ImproperlyConfigured` when Django starts. A key that names nothing declared draws `page_tours.W002`. See [Tours from reusable apps](../developer/tours-from-reusable-apps.md).

```python
PAGE_TOURS_OVERRIDES = {"billing.welcome": "myproject.tours.WELCOME"}
```

## `PAGE_TOURS_TEXT`

A dictionary from the kind of declaration, `"tour"`, `"hint"` or `"checklist"`, to a dictionary of texts. It is read once, when the package is imported. A text set on a declaration wins over it. A kind or name the package does not have is ignored. See [Word every tour on the site](../developer/site-text.md) for every text.

```python
PAGE_TOURS_TEXT = {"tour": {"nextBtnText": "Continue"}, "hint": {"buttonText": "Understood"}}
```
