---
marp: true
---

# HTML, XML, and JSON

---

## HTML

- HTML is the *hypertext markup language* and at the core of the web.
- The world used to be very simple, today there also is
    - CSS (cascading style sheets) for specifying formats
    - JavaScript for dynamic content
- "Raw" HTML still works ;)
- There too much documentation to mention available in English
- Actually the German [SELFHTML](https://wiki.selfhtml.org/wiki/Startseite) is well done (probably the best in German)

```html
<html><head><title>Site Title</title></head>
<body>
  <!-- A comment -->
  <h1 id="site-title">Hello World!</h1>
  <p>Some Content</p>
</body>
<html>
```

---

## XML

- XML is the *extensible markup language*
- Used to define custom formats, sometimes returned by REST APIs.

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!-- A comment -->
<a-root-tag>
  <another-tag attribute="value" attr2="val2">some text</another-tag>
</a-root-tag>
```

---

## JSON

- JSON is the *JavaScript object notation*
- Very simple format language.
- Nowadays, *de facto* standard for exchanging data via REST.
- NB: no trailing commas! comments not possible

```json
{
    "key": "value",
    "a-list": [1, 2, 3, 4],
    "nesting": {
        "is": "very well possible"
    }
}
```
