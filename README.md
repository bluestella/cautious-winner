# cautious-winner

A personal "under construction" landing page built with AngularJS and Angular Material.

## What it does

Visitors see a page headed **"Oh! This is awkward."** with a short message: the owner is "soldering some wires, fixing broken circuit board" and will be back later. Below the message are links to the owner's social profiles (Twitter, GitHub, LinkedIn, Instagram), shown with Ionicons.

The page also works as a small Angular Material playground. `MainCtrl` drives animated progress indicators (determinate and indeterminate circular loaders, with a query/determinate mode that flips every ~7 seconds). These come from the Angular Material progress demo and aren't wired into the visible placeholder content yet.

The project is an early scaffold. The initial design and layout are done and the real content is still to come.

## Tech stack

| Area | Tool |
| --- | --- |
| Framework | AngularJS 1.4 (`ngRoute`, `ngAnimate`, `ngAria`, `ngCookies`, `ngMessages`, `ngResource`, `ngSanitize`, `ngTouch`) |
| UI | Angular Material, Bootstrap 3 |
| Scaffolding | [generator-angular](https://github.com/yeoman/generator-angular) 0.15.1 (Yeoman) |
| Build and tasks | Grunt 0.4, Bower |
| Tests | Karma, Jasmine, PhantomJS |
| Lint and style | JSHint, JSCS, EditorConfig |
| CI | Travis CI (`.travis.yml`) |

## Project structure

```
app/
  index.html               App shell: loads styles and scripts, header, <div ng-view>
  scripts/
    app.js                 Module `cautiousWinnerApp`, routes
    controllers/main.js    MainCtrl: progress-indicator animation state
    controllers/about.js   AboutCtrl: placeholder list of "awesome things"
  views/
    main.html              Home view: "be back later" message and social links
    about.html             About view (placeholder)
  styles/main.css          Site styles
test/
  spec/controllers/        Karma/Jasmine specs for each controller
  karma.conf.js            Karma configuration
Gruntfile.js               Build, serve, test and lint tasks
bower.json                 Front-end dependencies
package.json               Build and test tooling
```

### Routes

| Path | View | Controller |
| --- | --- | --- |
| `/` | `views/main.html` | `MainCtrl` (as `main`) |
| `/about` | `views/about.html` | `AboutCtrl` (as `about`) |
| anything else | redirects to `/` | n/a |

## Getting started

### Prerequisites

- Node.js and npm. The project targets old toolchains (Travis tests `0.10`, `0.12` and `iojs`), so an older Node version may be needed for the Grunt 0.4 plugins to install.
- Global tools: `npm install -g bower grunt-cli`

### Install

```bash
npm install
bower install
```

### Develop

```bash
grunt serve
```

Starts a local server with live reload and opens the app in your browser.

### Build

```bash
grunt
```

The default task lints, tests and builds an optimized bundle into `dist/`. It runs usemin, minification, `ngAnnotate` and file revisioning. `grunt build` runs the build step alone.

### Test

```bash
grunt test
```

Runs the Karma unit tests (`npm test` is an alias). The specs check that each controller initializes correctly.

## Configuration notes

- **Google Analytics:** `app/index.html` still has the placeholder ID `UA-XXXXX-X`. Replace it with a real ID or remove the snippet before deploying.
- **Page title and description:** `<title>` and `<meta name="description">` in `app/index.html` are empty.
- **Social links:** the profile URLs are hard-coded in `app/views/main.html`.

## Status and next steps

- Replace the placeholder copy with real content.
- Fill in the About view.
- Decide whether to use or remove the progress-indicator demo code in `MainCtrl`.
- Review the dependencies. AngularJS 1.x and Grunt 0.4 are no longer maintained.
