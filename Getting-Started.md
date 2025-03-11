# Getting Started with Twig

## Installation

```bash
go get github.com/semihalev/twig
```

## Basic Usage

```go
package main

import (
    "fmt"
    "github.com/semihalev/twig"
    "os"
)

func main() {
    // Create a new Twig engine
    engine := twig.New()
    
    // Add a template loader
    loader := twig.NewFileSystemLoader([]string{"./templates"})
    engine.RegisterLoader(loader)
    
    // Render a template
    context := map[string]interface{}{
        "name": "World",
        "items": []string{"apple", "banana", "orange"},
    }
    
    // Render to a string
    result, err := engine.Render("index.twig", context)
    if err \!= nil {
        fmt.Println("Error:", err)
        return
    }
    
    fmt.Println(result)
    
    // Or render directly to a writer
    err = engine.RenderTo(os.Stdout, "index.twig", context)
    if err \!= nil {
        fmt.Println("Error:", err)
        return
    }
}
```

## Installation Requirements

- Go 1.18 or higher
- No external dependencies required (all dependencies are included in Go's standard library)

## Running Tests

To run the test suite:

```bash
go test ./...
```

For tests with coverage report:

```bash
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

## Next Steps

- Review [Template Syntax](Template-Syntax) to learn about Twig's powerful templating capabilities
- Explore [Filters and Functions](Filters-and-Functions) to extend your templates
- Learn about [Macros](Macros) for creating reusable template components
