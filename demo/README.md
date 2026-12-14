# Try it live demo

This folder turns the package into a **Try it live** demo for the Umbraco Marketplace (a proof of concept): a throwaway Umbraco 17 site with the Visual Editor, the Clean starter kit and its content, deleted after 30 minutes.

| File | What it's for |
|---|---|
| `Dockerfile` | Builds the demo from the shared Try it live images. Copy it as it is. |
| `packages.props` | The NuGet packages to install: Arjo.UmbracoVisualEditor, Clean, and the runtime view compilation Clean's templates need. |
| `demo.json` | What visitors see: "What this package adds" and "Things to try". |
| `site/` | Files laid over the site: `Views/_ViewImports.cshtml` with `@using UmbracoVisualEditor.Extensions`, Clean's templates, and `appsettings.Demo.json`. |
| `demo-data/` | The snapshot: the SQLite database and media, copied out of a demo after Clean installed its content. |

Build and run it from the repo root:

```sh
docker build -f demo/Dockerfile -t visualeditor-demo .
docker run --rm -p 8080:8080 visualeditor-demo
```

Then open http://localhost:8080/umbraco and sign in as `demo@example.com` with the password `TryItLive!2026`. (On a Mac, Apple's `container` works the same way: `container build` and `container run`.) The full steps for package authors are in `AUTHORING.md` in the Try it live proof of concept.
