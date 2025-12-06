# Tailwind Split Bundles

Using multiple CSS config entrypoints for Tailwind, this project produces two CSS bundles. This is a complete example from [CSS Code-splitting with Tailwind](https://blog.otterlord.dev/posts/tailwind-bundles).

## Project Structure

This example uses a basic structure emulating the top-level complexity of a project containing both a marketing site and an app.

```txt
src/
├── components/
│   ├── app/
│   │   ├── AppComponent.astro
│   │   └── AppLayout.astro
│   ├── shared/
│   │   └── SharedComponent.astro
│   └── site/
│       └── SiteLayout.astro
├── pages/
│   ├── app/
│   │   └── index.astro
│   └── index.astro
└── styles/
    ├── app.css
    ├── shared.css
    └── site.css
```

`app.css` and `site.css` are the two Tailwind configs, imported in their respective layout components.
