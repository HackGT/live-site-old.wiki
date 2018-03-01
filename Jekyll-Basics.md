The live site is generated into a static HTML site using a program called Jekyll.  Jekyll provides a nice balance between dynamically-generated pages and the simplicity of static pages.  While you don't need to be an expert on Jekyll to create a live site, there are some useful terms to know:
* **Frontmatter** contains variables relevant to a specific page or the website as a whole.  It looks like this at the top of the file:
```yaml
---
variable: value
another_variable: 3
an_array:
  - element1
  - element2
an_object:
  property: value
  array_property:
    - value
    - value
---
```