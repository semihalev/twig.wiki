# Template Syntax

Twig provides a rich template syntax that is both powerful and easy to read. This page covers the basic syntax elements available in Twig for Go.

## Basic Syntax Elements

- **Variable printing**: `{{ variable }}`
- **Control structures**: `{% if %}`, `{% for %}`, etc.
- **Filters**: `{{ variable|filter }}`
- **Functions**: `{{ function(args) }}`
- **Comments**: `{# comment #}`

## Variable Output

Variables are printed using the double curly brace syntax:

```twig
{{ variable }}
{{ user.name }}
{{ array[0] }}
{{ object.method() }}
```

## Control Structures

### If Statements

```twig
{% if user.isAdmin %}
    <p>Welcome, admin\!</p>
{% elseif user.name %}
    <p>Welcome, {{ user.name }}\!</p>
{% else %}
    <p>Welcome, guest\!</p>
{% endif %}
```

### For Loops

```twig
<ul>
{% for item in items %}
    <li>{{ item }}</li>
{% endfor %}
</ul>

{# With a key-value pair (for maps/dictionaries) #}
<dl>
{% for key, value in data %}
    <dt>{{ key }}</dt>
    <dd>{{ value }}</dd>
{% endfor %}
</dl>

{# With else for empty collections #}
<ul>
{% for item in items %}
    <li>{{ item }}</li>
{% else %}
    <li>No items found.</li>
{% endfor %}
</ul>
```

## Template Inheritance

### Base Template

```twig
{# base.twig #}
<\!DOCTYPE html>
<html>
<head>
    <title>{% block title %}Default Title{% endblock %}</title>
</head>
<body>
    <header>{% block header %}Default Header{% endblock %}</header>
    <main>{% block content %}{% endblock %}</main>
    <footer>{% block footer %}Default Footer{% endblock %}</footer>
</body>
</html>
```

### Child Template

```twig
{# page.twig #}
{% extends "base.twig" %}

{% block title %}My Page Title{% endblock %}

{% block content %}
    <h1>Welcome to my page</h1>
    <p>This is the content of my page.</p>
{% endblock %}
```

## Including Templates

```twig
{# Include another template #}
{% include "header.twig" %}

{# Include with variables #}
{% include "product.twig" with {'name': 'Laptop', 'price': 999.99} %}

{# Include and only pass specific variables #}
{% include "product.twig" with {'name': 'Laptop'} only %}
```

## Expressions

Twig supports various expressions:

```twig
{# Math operations #}
{{ 1 + 2 }}
{{ 10 - 5 }}
{{ price * 1.2 }}
{{ total / 4 }}

{# Comparisons #}
{% if age > 18 %}
    <p>Adult</p>
{% endif %}

{# Logical operators #}
{% if user.isAdmin and user.isActive %}
    <p>Active admin</p>
{% endif %}

{# Ternary operator #}
{{ user.isAdmin ? 'Admin' : 'User' }}

{# String concatenation #}
{{ "Hello, " ~ name ~ "\!" }}

{# Array literals #}
{% set fruits = ['apple', 'banana', 'orange'] %}

{# Object/map literals #}
{% set person = {'name': 'John', 'age': 30} %}
```

## Set Statement

Set variables within a template:

```twig
{% set name = "John" %}
{% set items = [1, 2, 3] %}
{% set user = {'name': 'John', 'age': 30} %}

{# Multiple assignments #}
{% set foo, bar = 'foo', 'bar' %}

{# Block assignment #}
{% set content %}
    <h1>Title</h1>
    <p>Paragraph</p>
{% endset %}
```

## Verbatim Tag

Output Twig syntax without processing it:

```twig
{% verbatim %}
    This {{ will not be processed }} as a variable.
    {% if statements won't be executed %}
{% endverbatim %}
```

## Apply Tag

Apply filters to blocks of content:

```twig
{% apply upper %}
    This text will be converted to uppercase.
    {{ variable }} will also be uppercase.
{% endapply %}
```

## String Escape Sequences

Twig supports standard string escape sequences:

```twig
{{ "Line with \n a newline character" }}
{{ "Quotes need escaping: \"quoted text\"" }}
{{ "Use \\ for a literal backslash" }}
{{ "Escape Twig syntax: \{\{ this is not a variable \}\}" }}
```

The following escape sequences are supported:
- `\n`: Newline
- `\r`: Carriage return
- `\t`: Tab
- `\"`: Double quote
- `\'`: Single quote
- `\\`: Backslash
- `\{`: Left curly brace (to avoid being interpreted as Twig syntax)
- `\}`: Right curly brace (to avoid being interpreted as Twig syntax)
