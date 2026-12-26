# Docsy Example

[Docsy][] is a [Hugo theme module][] for technical documentation sites,
providing easy site navigation, structure, and more. This **Docsy Example
Project** pulls in the Docsy theme as a Hugo module, together with its
dependencies, and provides a skeleton documentation structure for you to use.
For Docsy documentation, see the [Docsy user guide][].

This project is hosted on [Netlify][] at [example.docsy.dev][].

This is not an officially supported Google product. This project is currently
maintained.

## Using this project as a template

To create your own site from this project, follow [Start with a prepopulated
site][template-guide] in the Docsy user guide, which walks through cloning or
templating this repo and previewing the result.

Your site inherits this repo's npm settings: review [`.npmrc`](.npmrc), which
says what each one does, and keep the ones you want.

## Running the website locally

Install the [prerequisites][]: Node.js and npm (minimum versions enforced at
install time), plus Go and Git. Hugo itself comes with the install below; for
what that install needs from your system, see [hugo-gh-installer][]. On Windows,
npm scripts run under Bash (which ships with
[Git for Windows](https://gitforwindows.org/)): make sure `bash` is on your
`PATH`.

From the repo root folder, install the site's dependencies:

```bash
npm run install:safe
```

This performs a clean, script-free install of the pinned dependencies, then gets
the pinned Hugo version from Hugo's GitHub releases. For dependency management
(lockfile, generated theme manifest, Hugo updates), see the [maintainer
notes][].

Then run:

```bash
npm run serve
```

Run Hugo through the npm scripts, as above: they put the [Dart Sass][] `sass`
CLI from `node_modules` on the `PATH`; a direct `hugo` invocation fails without
it.

## Troubleshooting

For build and preview problems, see the user guide's [prerequisites][] and
[troubleshooting][] pages.

[Dart Sass]:
  https://www.docsy.dev/docs/get-started/docsy-as-module/installation-prerequisites/#install-dart-sass
[Docsy user guide]: https://docsy.dev/docs
[Docsy]: https://github.com/docsy/docsy
[maintainer notes]: CONTRIBUTING.md#maintainer-notes
[example.docsy.dev]: https://example.docsy.dev
[Hugo theme module]: https://gohugo.io/hugo-modules/
[hugo-gh-installer]: https://github.com/docsy/hugo-gh-installer
[Netlify]: https://netlify.com
[prerequisites]:
  https://www.docsy.dev/docs/get-started/docsy-as-module/installation-prerequisites/
[template-guide]:
  https://www.docsy.dev/docs/get-started/docsy-as-module/example-site-as-template/
[troubleshooting]: https://www.docsy.dev/docs/get-started/troubleshooting/

<!-- cSpell:ignore hugo docsy -->
