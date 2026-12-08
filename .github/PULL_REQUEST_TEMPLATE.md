<!--🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅

You can expedite processing of your PR by using this template to provide context
and additional information. AI tools may draft this template, but the contributor
must review every claim and disclosure for accuracy before opening the PR.
Before actually opening a PR please make sure that it does NOT fall into any of
the following categories:

🚫 Spam PRs (accidental or intentional) - these will result in a 30-days or even
∞ ban from interacting with the project depending on reoccurrence and severity.

🚫 Lazy typo fixing PRs - if you fix a typo in a file, your PR will only be merged
if all other typos in the same file are also fixed with the same PR.

🚫 If you fail to provide any _Description_ below, your PR will be considered spam.

🚫 If the _Tool Claims_ you check below do not match the tool data in your PR,
or lack the requested details, your PR will not be merged.

🚫 If you do not check one of the _AI Tool Disclosure_ boxes below, your PR will
not be merged. If you used AI tools to assist you with any part of this
contribution (including this PR description), but fail to provide the required
disclosure, your PR will not be merged.

🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅-->

### Description

<!-- ✍️-->
A clear and concise summary of the change and which issue (if any) it fixes.
Include relevant motivation and context.

### Tool Claims

<!--
If your PR does not add or modify a tool description, delete this entire section.

Tool descriptions must follow the schema:
https://github.com/CycloneDX/tool-center/blob/main/schemas/tool.schema.json
Each enum has a corresponding `meta:enum` describing the meaning of the value.
By opening the PR, you confirm that you understand the claimed properties.

Check a claim only if it applies to the tool. Leave it unchecked and provide no
reasoning if the claim does not apply.
-->

#### Availability

- [ ] The tool claims the availability `OPEN_SOURCE`  
  > Freely available under an open-source license.
  - [ ] The respective `repository_url` is present and correct
- [ ] The tool claims the availability `OSI_APPROVED`  
  > The tool is licensed under an OSI-approved open-source license.
  - License (SPDX ID): `[e.g. MIT, Apache-2.0, GPL-3.0-or-later]`
  - Evidence: `[Direct link to the tool's license file]`

#### Functions

- [ ] The tool claims the function `AUTHOR`  
  > Tools that human authors can use to create CycloneDX BOMs.
  <!--
  Authoring is a manual task: the human is the actor. Tools that generate BOMs
  automatically do not qualify, even with a human in the loop.
  Read this first: https://github.com/CycloneDX/tool-center/issues/130
  -->
  - Reasoning: `[Describe specific CycloneDX authoring capabilities]`
  - Evidence: `[Link to documentation or README section showing this capability]`
- [ ] The tool claims the function `TRANSFORM`
  > Tools that transform CycloneDX into other formats or transform other formats into CycloneDX.
  - Reasoning: `[Describe specific transformation capabilities]`
  - Evidence: `[Link to documentation or README section showing this capability]`
- [ ] The tool claims the function `ANALYSIS`
  > Tools that can analyze CycloneDX BOMs.
  - Reasoning: `[Describe specific analysis capabilities]`
  - Evidence: `[Link to documentation or README section showing this capability]`

### AI Tool Disclosure

- [ ] My contribution does not include any AI-generated content
- [ ] My contribution includes AI-generated content, as disclosed below:
  - AI tools: `[e.g. GitHub Copilot, ChatGPT, JetBrains Junie]`
  - Models and versions: `[e.g. GPT-4.1, Claude Haiku 4.5, Gemini 2.5 Pro]`
  - Prompts: `[Summarize the key prompts or instructions given to the AI tools]`
