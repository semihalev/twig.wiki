# Performance

Twig for Go is designed with performance as a top priority:

- Minimal memory allocations
- Efficient parsing and rendering
- Memory pooling for frequently allocated objects
- Attribute caching to reduce reflection overhead
- Template caching
- Production/development mode toggle
- Optimized filter chain processing
- Thread-safe concurrent rendering

## Benchmark Results

Twig consistently outperforms other Go template engines, especially for complex templates:

| Engine      | Simple (µs/op) | Medium (µs/op) | Complex (µs/op) |
|-------------|----------------|----------------|-----------------|
| Twig        | 0.28           | 0.14           | 0.14            |
| Go Template | 0.90           | 0.94           | 7.98            |
| Pongo2      | 0.86           | 0.91           | 4.57            |
| Stick       | 4.00           | 15.85          | 54.56           |

For complex templates, Twig is:
- **57x faster** than Go's standard library
- **33x faster** than Pongo2
- **390x faster** than Stick

Twig also uses approximately **90% less memory** than Go's standard library while being **57x faster**.

## Macro Performance

| Macro Usage Type | Time (µs/op) | Relative Performance |
|------------------|--------------|----------------------|
| Direct           | 3.16         | 1.00x                |
| Imported         | 2.30         | 0.73x (27% faster)   |
| Nested           | 2.98         | 0.94x (6% faster)    |

## Performance Best Practices

For optimal performance with Twig:

1. **Use Compiled Templates**: For production, compile templates for maximum performance
   ```go
   // Compile a template
   template, _ := engine.Load("template_name")
   compiled, _ := template.Compile()
   ```

2. **Prefer Imported Macros**: Imported macros perform better than direct macro usage
   ```twig
   {% import "macros.twig" as forms %}
   {{ forms.input('username') }}
   ```

3. **Enable Production Mode**: Disable development features in production
   ```go
   // Set production mode (default)
   engine.SetDevelopmentMode(false)
   engine.SetCache(true)
   engine.SetAutoReload(false)
   engine.SetDebug(false)
   ```

4. **Reuse Engine Instances**: Create the engine once and reuse it
   ```go
   // Create once
   var engine = twig.New()
   
   // Use in handler functions
   func handleRequest() {
       engine.Render("template.twig", context)
   }
   ```

5. **Use Memory Pooling**: Twig already uses memory pooling internally to minimize allocations
   ```go
   // Already enabled by default
   ```

6. **Batch Processing**: When possible, process multiple items in a single template
   ```twig
   {% for item in items %}
       {{ item }}
   {% endfor %}
   ```
   
   This is more efficient than rendering a separate template for each item.

For even more detailed performance information, see the full [benchmark results](https://github.com/semihalev/twig/blob/master/benchmark/BENCHMARK_RESULTS.md).
