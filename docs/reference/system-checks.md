# System checks

The package registers Django system checks, so `python manage.py check` reports a mistake in its settings or declarations. All of them are warnings, and none stops the server. `page_tours.W001` is not used.

| Id | Raised when | Fix |
|---|---|---|
| `page_tours.W002` | A key of `PAGE_TOURS_OVERRIDES` names no tour, set of hints or checklist that is declared. The entry changes nothing. | Rename the key to the declaration's current name. |
| `page_tours.W003` | `PAGE_TOURS_CLASSES`, or an app's `page_tour_classes`, names a part that does not exist. The message lists the parts. | Use one of the parts in [Settings](settings.md). |
| `page_tours.W004` | The classes setting is not a dictionary, or a value is not one string of class names. The entry is skipped. | Write each value as one string. |
| `page_tours.W005` | Two declarations with different content share a name, so a browser that saw one counts them all as seen. Declarations of different kinds under one name are always reported. | Give each its own name. A reusable app uses `<app_label>.<name>`. |

`W002` and `W005` read the URLconf first, so every declaration in a routed view's module is known. Two declarations of one class with the same content count as one, whatever their version, autoplay or the ids a checklist's app reports done, so a tour used on several views is not reported.
