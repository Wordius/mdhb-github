+++
title = "A breadcrumbs implementation for static site generator Zola"
description = "Breadcrumbs are not universally shown everywhere, but I thought they would be useful as a means of navigating this site, which is built in Zola"
date = 2026-12-22
[taxonomies]
tags = ["Zola", "breadcrumbs", "navigation", "tera"]
+++

Zola is the static site generator I used to build this site. No themes were used in its creation, because I wanted to keep it as simple as possible; only a lonely `css` file to describe its layout. The trouble is when it comes to the details, I need to work out a solution for myself. Here’s how I added a breadcrumb trail.

### The breadcrumb block

Zola’s `page` and `section` objects both have an `ancestors` field (an array of parent section paths), which is designed for generating breadcrumbs. Below is a reusable breadcrumb block that can be directly inserted into `page.html` and `section.html`.

### The code

```html
{# templates/partials/breadcrumbs.html #}
{% block breadcrumb %}
<div class="breadcrumb-container">
    {# NOTE: take out backticks surrounding get_url #}
    <a class="breadcrumb-path" href="{{ `get_url`(path="") }}">Home</a>

    {# Compatible with page and section templates: prioritise section, fallback to page #}
    {% set current = section | default(value=page) %}

    {% for ancestor in current.ancestors %}
        {# ancestors' first element is usually the index section, skip to avoid duplicating Home #}
        {% if loop.first %}
            {% continue %}
        {% endif %}
        <span class="breadcrumb-separator"> / </span>
        {% set parent = get_section(path=ancestor) %}
        <a class="breadcrumb-path" href="{{ parent.permalink }}">{{ parent.title }}</a>
    {% endfor %}

    <span class="breadcrumb-separator"> / </span>
    <a class="breadcrumb-path active" href="{{ current.permalink }}">{{ current.title }}</a>
</div>
{% endblock breadcrumb %}
```

### Usage

In `page.html` or `section.html`, add it via `extends` or `include`:

```html
{# page.html #}
{% extends "base.html" %}
{% block content %}
    {% include "partials/breadcrumbs.html" %}
    {# ... page content ... #}
{% endblock content %}
```

```html
{# section.html, e.g. notes-single.html #}
{% extends "base.html" %}
{% block content %}
    {% include "partials/breadcrumbs.html" %}
    {# ... section content ... #}
{% endblock content %}
```

### Takeaways

- **`ancestors` field**: Both `page.ancestors` and `section.ancestors` contain paths from the index section to the parent section, so `get_section(path=ancestor)` can be used to retrieve the parent section object and its `title` and `permalink`.
- **`section | default(value=page)`**: This pattern allows the same code to work in both `page.html` (where the `page` variable exists) and `section.html` (where the `section` variable takes over), avoiding undefined variable errors.  
- **Skipping the first ancestor**: The first element of `ancestors` is typically the index section (e.g. the homepage), which is already manually output as ‘Home’. Skipping it prevents the breadcrumb from showing ‘Home / Home / ...’.

*Haven’t found what you’re looking for? Try this site’s list of recommended [markdown editors](/markdown-editors/).*
