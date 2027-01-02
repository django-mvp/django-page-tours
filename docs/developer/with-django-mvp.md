# Use it with django-mvp

[django-mvp](https://github.com/django-mvp/django-mvp) and Django Page Tours do not depend on each other. django-mvp lists the package among the ones that work with it, and a django-mvp project installs and uses it like any other Django project.

## Add the assets to django-mvp's base template

Your base template extends django-mvp's and puts the stylesheet and scripts in its `head` block. Call `{{ block.super }}` first, because overriding `head` without it drops the stylesheet and scripts django-mvp puts there:

```django
{% extends "mvp/base.html" %}
{% load static %}

{% block head %}
  {{ block.super }}
  <link rel="stylesheet" href="{% static 'page_tours/page-tours.css' %}">
  <script src="{% static 'page_tours/vendor/driver.js-1.11.0/driver.js.iife.js' %}" defer></script>
  <script src="{% static 'page_tours/page-tours.js' %}" defer></script>
{% endblock head %}
```

The rest is as in [Installation](installation.md): add `"page_tours"` to `INSTALLED_APPS`, declare a tour in a view and output it in the page's template. See [Styling tours](styling-tours.md) for the classes to style a tour with.

## Mounted apps

An app that ships its own pages, and a tour for each, names its tours `<app_label>.<name>` so a project can change or turn them off by name. See [Tours from reusable apps](tours-from-reusable-apps.md).
