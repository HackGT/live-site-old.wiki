The live site is generated into a static HTML site using a program called Jekyll.  Jekyll provides a nice balance between dynamically-generated pages and the simplicity of static pages.  While you don't need to be an expert on Jekyll to create a live site, there are some useful terms to know:
* **Frontmatter** - The frontmatter is the part of the file at the very top, located in between two sets of `---`.  It defines variables that will be used when the page is turned into its final HTML form.  Frontmatter is defined using a language called [YAML](http://yaml.org/) (YAML Ain't Markup Language).  Here's an example frontmatter:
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