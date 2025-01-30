Components will use versioning.

Each component will have its field values saved in the database, the rendered HTML and the component version.

During render, if the version is the same, the renderer will be invoked to generate the HTML, but if the version is not the same, the saved HTML will be shown.

That way, the user can choose to update the new component to the newer version.

Each component will have a subdirectory for each version with the settings and the asset.

```bash
├── heading
│   ├── heading.info.yaml
│   └── versions
│       └── 0.0.1
│           ├── settings.yaml
│           └── templates
│               └── heading.html.twig
├── image
│   ├── image.info.yaml
│   └── versions
│       └── 0.0.1
│           ├── settings.yaml
│           └── templates
│               └── image.html.twig
└── text
    ├── text.info.yaml
    └── versions
        └── 0.0.1
            ├── settings.yaml
            └── templates
                └── text.html.twig
```