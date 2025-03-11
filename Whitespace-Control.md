# Whitespace Control

Twig provides fine-grained control over whitespace in templates using dash modifiers (`-`). This feature helps create clean, readable template code while ensuring the output has precisely the whitespace you want.

## Basic Concept

In templates, readability often requires indentation, line breaks, and spaces. However, these extra whitespace characters can affect the rendered output. Whitespace control allows you to:

1. Keep your templates readable with proper indentation
2. Remove unwanted whitespace in the output
3. Control exactly where whitespace appears in the final result

## Dash Modifiers

The dash (`-`) modifier can be added to the beginning or end of any Twig tag to control whitespace:

### For Variable Output (`{{ }}`)

- `{{- ... }}`: Removes whitespace before the output
- `{{ ... -}}`: Removes whitespace after the output
- `{{- ... -}}`: Removes whitespace both before and after

### For Block Tags (`{% %}`)

- `{%- ... %}`: Removes whitespace before the block tag
- `{% ... -%}`: Removes whitespace after the block tag
- `{%- ... -%}`: Removes whitespace both before and after

### For Comments (`{# #}`)

- `{#- ... #}`: Removes whitespace before the comment
- `{# ... -#}`: Removes whitespace after the comment
- `{#- ... -#}`: Removes whitespace both before and after

## Examples

### Basic Example

```twig
<div>
    {{ value }}
</div>
```

Output (with whitespace):
```html
<div>
    Value
</div>
```

With whitespace control:
```twig
<div>
    {{- value -}}
</div>
```

Output (whitespace removed):
```html
<div>Value</div>
```

### Controlling Whitespace in For Loops

Without whitespace control:
```twig
<ul>
    {% for item in items %}
        <li>{{ item }}</li>
    {% endfor %}
</ul>
```

Output:
```html
<ul>
        <li>Item 1</li>
        <li>Item 2</li>
        <li>Item 3</li>
</ul>
```

With whitespace control:
```twig
<ul>
    {%- for item in items %}
        <li>{{ item }}</li>
    {%- endfor %}
</ul>
```

Output:
```html
<ul>
        <li>Item 1</li>
        <li>Item 2</li>
        <li>Item 3</li>
</ul>
```

For more aggressive whitespace control:
```twig
<ul>
    {%- for item in items -%}
        <li>{{- item -}}</li>
    {%- endfor -%}
</ul>
```

Output:
```html
<ul><li>Item 1</li><li>Item 2</li><li>Item 3</li></ul>
```

### Partial Whitespace Control

You can control only the whitespace you care about:

```twig
{% if condition -%}
    This will have no whitespace after the if tag.
{%- else -%}
    This will have no whitespace before or after the else tag.
{% endif %}
```

### HTML Generated Content

When generating HTML, whitespace control is particularly useful:

```twig
<div class="container">
    {%- if showHeader %}
        <header>
            <h1>{{- title -}}</h1>
        </header>
    {%- endif %}
    <main>
        {{- content -}}
    </main>
</div>
```

## Best Practices

### 1. Be Consistent

Choose a consistent approach to whitespace control throughout your templates:
- Use it for all blocks of a certain type
- Document your whitespace conventions
- Apply similar rules for similar structures

### 2. Focus on Output Readability

The main goal should be readable output, not just compact code:
- For HTML, focus on generated source readability
- For plain text output, maintain meaningful whitespace
- For JSON or other data formats, ensure valid format

### 3. Use Sparingly for Maintenance

Don't overuse whitespace control if it makes templates harder to maintain:
- Balance readability with output control
- Add comments explaining complex whitespace control
- Consider templates that may be edited by others

### 4. Common Use Cases

Apply whitespace control in these common scenarios:
- Loop output with no extra newlines
- Conditional blocks with clean indentation
- Inline output in attributes or text
- HTML generation where whitespace affects layout

## When to Use Spaceless Filter Instead

For more complex HTML whitespace removal, consider the `spaceless` filter or `apply spaceless` tag approach:

```twig
{% apply spaceless %}
    <div>
        <strong>Hello</strong>
    </div>
{% endapply %}
```

Output:
```html
<div><strong>Hello</strong></div>
```

The main differences:
- **Dash modifiers**: Control whitespace immediately before/after tags
- **Spaceless filter**: Removes whitespace between HTML tags
- **Verbatim content**: Pure whitespace nodes between tags

## Technical Details

Whitespace trimming happens during parsing and affects how nodes are created:
1. When a dash modifier is encountered, the parser marks the whitespace for removal
2. The whitespace is then removed from the parsed content
3. This affects the creation of TextNodes in the template parse tree

In the current implementation, the following types of whitespace are removed:
- Spaces
- Tabs
- Newlines
- Carriage returns

## Tips and Tricks

### Debugging Whitespace Issues

If you're having trouble with whitespace, try:
1. Viewing the page source to see the actual HTML output
2. Replace spaces with visible characters for debugging
3. Add HTML comments to identify where whitespace is coming from

### Combining with Spaceless Filter

For maximum control, combine whitespace modifiers with the spaceless filter:

```twig
{% apply spaceless %}
    <div>
        {{- content -}}
    </div>
{% endapply %}
```

### Preserving Important Whitespace

To preserve important whitespace while removing others:

```twig
<pre>
    {{- "\n" -}}{{ code }}{{- "\n" -}}
</pre>
```

This removes any whitespace around the code but preserves the explicit newlines you added.