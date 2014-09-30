Dagre is a JavaScript library that makes it easy to lay out directed graphs on
the client-side.

# Table of Contents

* [Design Priorities](#design-priorities)
* [Installing](#installing)
    * [NPM Install](#npm-install)
    * [Bower Install](#bower-install)
    * [Source Build](#source-build)
* [Bug Tracking](/cpettitt/dagre/issues)
* [[Contributing]]
* [License](#license)


## Design Priorities

1. **Completely client-side computed layout**. There are great, feature-rich
   alternatives, like [graphviz](http://www.graphviz.org), if client-side
   layout is not a requirement for you.

2. **Speed**. Dagre must be able to draw medium sized graphs quickly, potentially
   at the cost of not being able to adopt more optimal or exact algorithms.

3. **Rendering agnostic**. Dagre requires only very basic information to lay out
   graphs, such as the dimensions of nodes. You're free to render the graph using
   whatever technology you prefer. We use [D3][]
   in some of our examples and highly recommend it if you plan to render using
   CSS and SVG.

## Installing 

### NPM Install

Before installing this library you need to install the [npm package manager](http://npmjs.org/).

To get dagre from npm, use:

    $ npm install dagre

### Bower Install

You can install dagre with bower using the following command:

    $ bower install dagre

### Source Build

Before building this library you need to install the [npm package manager](http://npmjs.org/).

Check out this project and run this command from the root of the project:

    $ make dist

This will generate `dagre.js` and `dagre.min.js` in the `dist` directory
of the project.

## License

Dagre is licensed under the terms of the MIT License. See [LICENSE](/cpettitt/dagre/blob/master/LICENSE) for details.