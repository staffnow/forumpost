# Forum Outreach Workspace — GitHub Pages edition

A static browser app based on the supplied HTML design and its 10,000 search parameters. It can be served by GitHub Pages because it uses HTML, CSS, JavaScript, and JSON only.

## Publish at staffnow.github.io/forum-post

1. Download and extract the static app bundle.
2. Copy the **contents** of the forum-outreach-static folder into the root of the forum-post repository. The repository root should contain index.html, .nojekyll, README.md, assets/, and data/.
3. Commit and push those files to the branch used by Pages.
4. In the repository, open Settings → Pages. Set the publishing source to the branch and root folder containing index.html.
5. Wait for the Pages deployment to finish, then open https://staffnow.github.io/forum-post/.

The root index.html is the site entry point. Do not upload only the ZIP or leave index.html inside a nested forum-outreach-static folder. GitHub Pages does not execute PHP; this edition has no PHP files.

## Workflow

1. Enter and save a display name in the browser.
2. Claim the next unused parameter. Click Find Forums to open Google, then select a relevant public discussion.
3. Save that discussion's URL and question or thread context. Copy the generated prompt into ChatGPT or Gemini.
4. Review the suggested draft for factual accuracy, relevance, and the forum's rules. The prompt treats Tune Talk, CelcomDigi, and U Mobile equally and prohibits forced brand mentions, invented facts, fake personal experiences, and repetitive spam.
5. Sign in to the forum yourself and publish manually. Record the published URL and complete the review checks.
6. The assignment moves to the local report, and the browser can claim another parameter.

The page does not create forum accounts or submit forum posts.

## Static edition limits

GitHub Pages has no application server or shared database. Claims, discussion details, and history are stored in the current browser's local storage:

- Claims are not shared with coworkers, other browsers, or other devices. Two people can receive the same parameter.
- The page supports one active assignment per browser, not one active assignment per authenticated person.
- There is no login system, administrator dashboard, protected admin action, or central report. The CSV download contains only the report in the current browser.
- Clearing browser storage erases its claim history and can make those parameters available again in that browser.
- Client-side URL checks and local storage are for convenience; users can alter or bypass them. Do not use this edition where globally unique allocation or server-side access control is required.

The parameter list lives in data/keywords.json. To change it, edit that JSON array in the repository and publish the change. Keep each parameter as a string and avoid duplicates.

## Local preview

Because the app loads data/keywords.json with fetch, serve this folder over HTTP instead of opening index.html directly as a file. From this folder, run a local static server such as:

    python -m http.server 8000

Then open http://127.0.0.1:8000/.
