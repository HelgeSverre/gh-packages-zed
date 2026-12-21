<h1 align="center">Playwright Snippets for Zed</h1>

<p align="center">
  Playwright snippets and task templates for the <a href="https://zed.dev">Zed</a> editor.
</p>

> [!NOTE]
> Not affiliated with or endorsed by Microsoft or the Playwright project.
> Inspired by the open-source VS Code extension
> [microsoft/playwright-vscode](https://github.com/microsoft/playwright-vscode)
> (Apache-2.0).

## Install

Install as a dev extension:

1. In Zed, open the Extensions page and click **Install Dev Extension**, or run
   `zed: install dev extension` from the command palette.
2. Select the repository root — the folder containing `extension.toml`.

## Snippets

Available in TypeScript and JavaScript files. Type the prefix and press
<kbd>Tab</kbd>.

| Prefix       | Inserts                                                    |
|:-------------|:-----------------------------------------------------------|
| `pwimport`   | `import { test, expect } from '@playwright/test';`         |
| `pwtest`     | `test('…', async ({ page }) => { … })` with a `page.goto`  |
| `pwdescribe` | `test.describe('…', () => { … })` with one test inside     |
| `pwgoto`     | `await page.goto('…');`                                    |
| `pwclick`    | `await page.getByRole('button', { name: '…' }).click();`   |
| `pwfill`     | `await page.getByLabel('…').fill('…');`                    |
| `pwvisible`  | `await expect(page.getByText('…')).toBeVisible();`         |
| `pwtitle`    | `await expect(page).toHaveTitle(/…/);`                     |
| `pwurl`      | `await expect(page).toHaveURL(/…/);`                       |

## Tasks

The extension doesn't register tasks itself. Copy the entries from
[`tasks/playwright.tasks.json`](tasks/playwright.tasks.json) into the array in
your Playwright project's `.zed/tasks.json`, then run `task: spawn`.

| Task                                     | Runs                                       |
|:-----------------------------------------|:-------------------------------------------|
| `playwright: test current file`          | `npx playwright test <file>`               |
| `playwright: test current file (headed)` | `npx playwright test <file> --headed`      |
| `playwright: test all`                   | `npx playwright test`                      |
| `playwright: UI mode`                    | `npx playwright test --ui`                 |
| `playwright: codegen`                    | `npx playwright codegen <selected text>`   |
| `playwright: show HTML report`           | `npx playwright show-report`               |
| `playwright: install browsers`           | `npx playwright install`                   |

The test tasks save all edited files first. `codegen` opens the selected text
as its URL, or `https://example.com` when nothing is selected.

Requires Node (`npx`) and `@playwright/test` installed in your project.

> [!NOTE]
> The "current file" tasks pass only the file name, not its path, because
> Playwright treats the argument as a regular expression and Windows path
> backslashes break the match. As a result, spec files with the same name in
> other folders run too. File names containing regex characters such as
> `[ ] ( ) + ?` don't match themselves, so those tasks find no tests.

## Limitations

Zed's extension API has no Test Explorer or webview panels, so this extension
can't offer the VS Code extension's test tree, record-at-cursor, or
pick-locator UI. See the
[Zed extension docs](https://zed.dev/docs/extensions/developing-extensions).
Tracked upstream requests and the exact API gaps:
[docs/upstream-zed-issues.md](docs/upstream-zed-issues.md).

## License

[MIT](LICENSE) for this extension's own files. "Playwright" is a trademark of
its respective owners; this project claims no rights in it.
