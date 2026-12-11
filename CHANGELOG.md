# Changelog

## 0.1.6

### Before-and-after screenshots

- `pagebeam capture` starts the application, follows saved journeys and
  saves screenshots, then compares them with another revision
  (`--compare-base`) or another environment (`--compare-environment`). The
  other revision is checked out separately, so your checkout stays as it is.
- `capture.environments` say how to start a run: a backend from a URL, a
  directory, a Compose image or mocked fixtures, a frontend, environment
  variables, and preparation, fixture and cleanup commands. Each service
  is ready when its URL answers.
- Changed files choose the journeys to run (`--base`, `--changed-files`).
  Screens linked to the change must each get a screenshot, or the run is
  reported as incomplete. Changes with no screen skip the browser.
- `shot.route` names the page a screenshot must show, and accepts patterns
  such as `/files/:id` for records only known while the journey runs.
- With a model configured, `--mode auto` reads the diff and picks the screen
  states to compare, including open menus and both responsive widths.
  `pagebeam session` lets a caller direct a journey step by step over JSON
  lines.
- Each run writes `report.md`, `outcome.json` and its screenshots.
  `--html` adds an HTML page and `--diff-images` adds pixel difference
  previews.
- Captures take the `desktop` viewport unless `--viewport` asks for others.
- Values typed from environment variables are masked in screenshots and
  reports.
- The GitHub action runs captures on pull requests.

### Configuration

- `extends` builds a configuration on one or more others, so local and CI
  setups share journeys.
- `${env:NAME}`, `${env:NAME:-fallback}` and `{ $env: NAME }` read values
  from the environment. A missing variable stops the run before anything
  starts.
- Seed commands accept an argument list and a `cwd`.
- A login can be explicitly anonymous.
- Steps can `press` keys, `type` text, `scroll` and run a `verify` module.
  `expect` can check a field's value, visible text, and that the element is
  inside the screenshot.

### Firefox

- `tours.browser` chooses the engine: `chromium` (default) or `firefox`.
  `--browser` and the action's `browser` input override it for one run.
- Firefox runs on Playwright's build of it. Recorded journeys still need
  Chromium and are refused in Firefox before a browser starts.
- Manifests and capture reports record the engine, and a comparison between
  engines is reported as incompatible.
- The action installs Playwright's Firefox when only the configuration asks
  for Firefox, not just when its `browser` input does, and installs its
  system libraries on Linux runners.

## 0.1.5

### Guided screenshots

- `pagebeam shoot` follows journeys through a running app, signed in as a
  named account, and saves screenshots at each viewport, 2x by default.
- Journeys live under `tours` in the config: targets, accounts and steps
  (`goto`, `click`, `fill`, `select`, `wait`, `expect`, `shot`).
- Accounts are contracts. A seeded account must pass its `requires` checks
  before any journey runs, and a failed check names the seed to run. A
  `fresh` account is a new user made by its seed on every run. Seeds run only
  on the targets they list, or on this machine when none are listed.
- Each run writes a `manifest.json` with the account, address and viewport of
  every shot, and the box of each element a shot focuses on.
- A login form that rejects the password stops the run instead of being
  photographed.

### Recorded journeys

- `record` on a journey also saves it as `recording.<viewport>.mp4`, with a
  drawn pointer, typing at a human pace and a hold after each step. The
  pointer is kept out of screenshots.
- The manifest gets a timeline for each recording: when each step starts and
  ends, and where its element sits in the video.
- Any step can carry a `note` saying what it does and why. Notes go into the
  manifest, so a voice over can be written from what the journey did.
- `--narration` gives the length of each step's voice over, by journey and
  step number. A step holds until its line has been said.
- Recording uses Chrome's screencast and the system `ffmpeg`. Without
  `ffmpeg`, a recorded journey exits 2 before a browser starts.

## 0.1.4

### Built sites first

- `check --build` builds the docs site the way its project does, then checks
  links against the pages it built. The site's framework is recognised from
  the files and packages it leaves behind, using the list Vercel maintains.
  Missing dependencies are installed from the lockfile, at the workspace root
  when the site is part of one. A build that fails exits 2.
- `--build=auto` builds only a docs site of its own with a recognised
  framework. The action uses it by default.
- Without a known framework, the folder a site drops from a page's path is
  learned from its build.
- When addresses can only be guessed and most links miss them, those links
  are reported once as unchecked instead of each as broken.

### Other fixes

- Docs in their own repository are addressed as their site serves them. A
  Starlight site's pages no longer look broken when the root is its repository.
- A setting the code reads, such as `env('X')` or `process.env.X`, counts as
  defined.
- `vendor/` is left out of applications by default.
- A public assets folder is no longer taken for a built site.

## 0.1.3

### A GitHub Action

`uses: pagebeam/pagebeam@v1` runs `check` or `fix` in CI. It checks out the
documentation and every product repository it names at `<owner>/<name>`, so a
config that says `path: ../dashboard` works in CI as it does on a laptop.

### Routes read by each framework's rules

- Next.js (App and Pages Router), SvelteKit, Remix, Nuxt and Astro routes are
  read by their own rules, including layouts, parent routes and optional
  segments.
- The Next.js config is parsed, not searched. `pageExtensions` and `basePath`
  come from the exported object only, so a value in a comment changes nothing.
  A config built by code makes the list of screens incomplete, and the run
  says so.
- In a repository with several applications, each follows its own Next.js
  config.
- Next.js pages written in `.js` or `.ts` are found through the dependency on
  `next`, and JSX in `.js` files is read.
- Pages in an extension the config adds, such as MDX, are read. A page no
  parser can read is named in the output.
- The home screen is matched to the home page.

### API coverage

- An operation counts as documented only where a reader sees its method with
  its path. A method belongs to the path right after it.
- Hidden HTML is not documentation, in the source or the built site.
- An operation named only in a component's attributes counts once the built
  site shows it.
- Citations carry their real line numbers.
- A built site too large to read in full is reported, not counted.

### Proposals

- The documentation is checked once every change is in place. A proposal that
  keeps a broken link, adds a dead external link or leaves a new finding is not
  published.
- Several drafts for one page no longer undo each other.
- `fix` says what it sent to the model and what it held back.

### Other fixes

- History that cannot be read makes the run fail (exit code 2) instead of
  reading as a repository with no history.
- `init` quotes folder names that YAML would read as something else, such as
  `true`.

## 0.1.2

The first release that installs and runs. See the
[release notes](https://github.com/pagebeam/pagebeam/releases/tag/v0.1.2).

## 0.1.1

Shipped the compiler's output instead of the bundle and could not start.
Deprecated.

## 0.1.0

First release.
