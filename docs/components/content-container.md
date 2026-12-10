---
title: Content Container
summary: Content Containers collect content into meaningful groups.
tags: [components, boxes, content container]
layout: guide
eleventyNavigation:
  key: Content Container
  parent: Components
  order: 152
  excerpt: Content Containers collect content into meaningful groups.
  img: /img/illustrations/illus-boxes.svg
pelican: true
---

## Best Practice

- Use Content Containers to group content together.
- They are the outermost container for content on the page or sections within a page.
- Use [Bootstrap container classes](/foundation/layout-grid/) as the immediate children.

## What’s the difference between the Content Container and the Bootstrap Containers?

The [Bootstrap container classes](https://getbootstrap.com/docs/5.3/layout/containers/) help control the responsive resizing of components and items on a page. The Pelican Content Container is the white box around a section of content on a page.

## Usage

{% include 'markup/content-container.njk' %}

```html
{% include 'markup/content-container.njk' %}
```

## Resources

- [Bootstrap Documentation - Containers](https://getbootstrap.com/docs/5.3/layout/containers/)
