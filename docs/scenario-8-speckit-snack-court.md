# Scenario 8 — Spec Kit · Snack Court

Use the **Spec-Driven Development** canvas in the **GitHub Copilot App** to build a small snack poll from a shared brief. [Watch or download the demo (MP4)](../media/videos/scenario-8-speckit-snack-court.mp4).

## GitHub Copilot App · terminal

Install the [scenario prerequisites](prerequisites.md#scenario-8-spec-kit--snack-court), then open the App's terminal in the parent directory where you want the new project:

```bash
mkdir snack-court-speckit && cd snack-court-speckit
uv tool install specify-cli
copilot plugin marketplace add github/spec-kit-copilot
copilot plugin install spec-kit-copilot-sdd@spec-kit-marketplace
```

In the App, start a local session rooted at `snack-court-speckit`. Changing directories in the terminal does not change the session's workspace.

## What to run next

In the demo session, ask Copilot to **Open Spec-Driven Development**. Let the canvas guide project setup, then work through these stages:

1. **Constitution:** Create project principles for code quality, testing, and maintainability.
2. **New feature → specify:** Paste the shared brief below into **Feature description** and select **Run specify**. Review the generated spec before moving on.
3. **Plan:** Generate the technical plan and confirm the polling logic and data stay in the browser.
4. **Tasks:** Generate the implementation checklist and check that it covers voting and reload behavior.
5. **Implement:** Run implementation from the canvas. Follow the generated run instructions to open Snack Court in your browser.

### Shared feature brief

```text
Build Snack Court: vote for one of three fixed snacks and see totals update immediately.
Use vanilla HTML/CSS/JS and localStorage. One vote per browser; preserve the choice and totals after reload. No accounts, admin, backend, or server sync.
```

## Verify the result

From a fresh browser profile, check that three snacks appear with zero votes. Cast one vote and confirm its total updates immediately. Reload and verify the selected snack and totals persist. Try voting again and confirm no second vote is counted. Totals belong to that browser profile, not to a shared poll across devices.
