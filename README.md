<p align="center"><img src="assets/icon.png" alt="GUI Test Studio" width="128" height="128"></p>

# GUI Test Studio for ChatGPT and Codex

Create, change and run **automated end-to-end tests** of Windows apps and web pages by asking Codex. Describe the
test in a prompt ("open the calculator, compute 12 × 7 and check that it shows 84") and Codex performs the steps on
your real screen with GUI Test Studio's tools, checks every result as it goes, and saves a test you can run again,
from a terminal or a CI/CD pipeline, and open in GUI Test Studio to edit it visually.

- **Create a test from a prompt**: Codex clicks, types, scrolls and drags, then checks texts, values, pictures,
  counts and layouts. A check that could not pass on the screen right now is refused with the reason.
- **Run it** and get a verdict, or open it in GUI Test Runner-Recorder for the full Confidence Report.
- **See why a run failed**: what each check expected and what the run found, with the pictures, what the AI said, and
  since when the test fails.
- **Change it in place** ("raise the wait to 5 seconds", "also check the total after step 5", "accept the new button"):
  Codex lists the changes and asks before anything is written.
- **Report and ship it**: a bug report as a PDF, a workbook or a Jira issue (only once you agree), a runner test for a CI
  machine, and the command and pipeline piece for GitLab, Azure DevOps, Jenkins, TeamCity or GitHub Actions.
- **From a specification**: Codex reads it and proposes the tests that verify its requirements. You approve them, it
  records each one, and you see which requirements pass, fail or have no test. Only a person confirms that a test
  verifies a requirement.
- **Add visual checks to the tests you already have**: Codex compares two screenshots, or the screen with a reference
  picture, with the same comparison a test uses. It says what changed, outlines it and keeps the evidence, with no test
  to record.
- **Web apps on every browser and device**: Chrome, Edge and Firefox, phones, tablets and desktop sizes.
- **From a Figma design**: a test made from a design exported with GUI Test Studio's Figma plugin, then the clicks
  and typing a user does on each screen, added by asking Codex.

## Requirements

- **Windows 10 or 11.**
- **GUI Test Studio installed**, from [guiteststudio.com/download](https://www.guiteststudio.com/download). The
  plugin finds its program `gts-mcp.exe` where the installer put it; nothing else to set up.
- **Node.js 18 or later** on the PATH ([nodejs.org](https://nodejs.org)), which starts the plugin's small launcher.
- **A GUI Test Studio account** on its free trial or a paid plan, signed in on this computer. Without one, every tool
  answers with how to sign in, and nothing else runs.

Works in the **ChatGPT desktop app** (Codex), the **Codex command line** and **Codex's VS Code extension**: the three
read one setting. A local tool like this one does not run in ChatGPT on the web or on a phone.

## Get started

1. Install GUI Test Studio and sign in (the app asks at its first start).
2. Add this plugin. In a terminal:

   ```
   codex plugin marketplace add GUITestStudio/gui-test-studio-codex
   codex plugin add gui-test-studio@gui-test-studio
   ```

   Or, without the plugin, connect the program itself with one command (GUI Test Runner-Recorder's **Create Test
   From Prompt** window does it for you with its **Connect** button):

   ```
   codex mcp add gui-test-studio -- "C:\Program Files\GUI Test Studio\Runner\gts-mcp.exe"
   ```

3. Ask: "With GUI Test Studio, open the calculator, compute 5 + 5 and verify the result shows 10."

## What this plugin runs, and what is sent

The plugin holds one small launcher (`server/index.js`, readable here): it finds `gts-mcp.exe`, the program GUI Test
Studio's installer puts on your computer, and hands Codex's connection over to it. When GUI Test Studio is not
installed, Codex is told to send you to [guiteststudio.com/download](https://www.guiteststudio.com/download) first, and
nothing runs. The plugin contains none of GUI Test Studio itself: without it installed and an account on its free trial
or a paid plan, the plugin does nothing. A skill tells Codex when to use it. Everything the tools do happens in that
program:

- **On your computer**: it moves the mouse, types and reads your screen (the windows' accessibility information, the
  page of a browser it opened, the screen's picture) to perform and check the test's steps, and writes the test files
  where you choose.
- **guiteststudio.com**: it checks that you are signed in with a valid trial or plan, whether a newer version of GUI
  Test Studio is published, and, unless you turn them off, sends anonymous usage statistics (for example that a test
  was created from a prompt and through which kind of AI assistant app). Never a test, a screenshot, a prompt or
  anything you type. See the [privacy policy](https://www.guiteststudio.com/privacy); the switch is under Preferences,
  General, Privacy in either application.
- **An AI provider**, only with a cloud provider (OpenAI unless you choose Anthropic or a local model in GUI Test
  Studio) and your own key, kept there or in the environment, and only when AI Smart Verification is on, or a run or a
  comparison asks for it (`ai_verification`): the two pictures that differ, or the
  part of the screen a failed text check looked at, so the AI can judge the difference.
- **Codex itself** receives what the tools answer, as with any tool: the words, and the pictures an answer shows, such as
  a screenshot or the outlined differences. `compare_images` and `save_screenshot` take `pictures: false` to leave them
  out.

Nothing is sent anywhere else.

## Documentation and support

- [Create a test from a prompt](https://www.guiteststudio.com/docs/claude), the guide (it says Claude; ChatGPT does the same)
- [support@guiteststudio.com](mailto:support@guiteststudio.com)

## Licence

Proprietary. Copyright (c) 2026 GUI Test Studio. All rights reserved. See [LICENSE](LICENSE).
