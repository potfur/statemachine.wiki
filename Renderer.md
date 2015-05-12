# Renderer

Renderer is a simple script that allows for presenting schemas/processes as graphs.

Renderer converts process aggregate from adapters into [DOT](http://en.wikipedia.org/wiki/DOT_%28graph_description_language%29) file.
That can be used to generate visual graphs.

Renderer also supports [Graphviz](http://graphviz.org/) to render graph as PNG or SVG.

```php
    $adapter = new ArrayAdapter([ /* schema definition */]);
    $renderer = new Renderer($adapter, 'path/to/dot/executable');
    $pathToDotFile = $renderer->dot('graph.dot');
    $pathToPNGFile = $renderer->png('graph.png');
    $pathToSVGFile = $renderer->svg('graph.svg');
```

## Comments

Comment attribute in states and events can be rendered only in SVG as node/edge tooltip visible when mouse cursor hovers over element.
