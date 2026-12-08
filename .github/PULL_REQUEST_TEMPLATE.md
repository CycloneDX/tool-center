<!--🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅

You can expedite processing of your PR by using this template to provide context
and additional information. Before actually opening a PR please make sure that it
does NOT fall into any of the following categories

🚫 Spam PRs (accidental or intentional) - these will result in a 30-days or even
∞ ban from interacting with the project depending on reoccurrence and severity.

🚫 Lazy typo fixing PRs - if you fix a typo in a file, your PR will only be merged
if all other typos in the same file are also fixed with the same PR

🚫 If you fail to provide any _Description_ below, your PR will be considered spam.
If you do not correctly check the _Claims_ box below, your PR will not be merged.

🚫 If you do not check one of the _AI Tool Disclosure_ boxes below, your PR will
not be merged. If you used AI tools to assist you in writing code, but fail to
provide the required disclosure, your PR will not be merged.

🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅🔅-->

### Description

<!-- ✍️-->
A clear and concise summary of the change and which issue (if any) it fixes. Should also include relevant motivation and context.

### Tool Claims

<!-- 
tool description follow the schema 
https://github.com/CycloneDX/tool-center/blob/main/schemas/tool.schema.json
and each `enums` has a respective `meta:enum` detailing the meaning of the values.
By opening the PR you a confirm that you've understood the meaning of the claimed properties.
-->
#### Availability 
- [ ] The tool claims the availability `OPEN_SOURCE`  
  <!-- OPEN_SOURCE - Freely available under an open-source license. -->
  - [ ] the respective `repository_url` is present and correct
- [ ] The tool claims the availability `OSI_APPROVED`  
  <!-- OSI_APPROVED - The tool is licensed under an OSI-approved open-source license. -->
  - License: `[e.g. MIT, Apache-2.0, CC BY-NC-ND etc]`
#### Functions
- [ ] The tool claims the function `AUTHOR`
  <!-- AUTHOR - Tools that human authors can use to create CycloneDX BOMs. -->
  <!-- Read this first: https://github.com/CycloneDX/tool-center/issues/130 -->
  - Reasoning: `[Summarize the authoring capabilities of the tool]`
- [ ] The tool claims the function `TRANSFORM`
  <!-- TRANSFORM - Tools that transform CycloneDX into other formats or transform other formats into CycloneDX. -->
  - Reasoning: `[Summarize the transformation capabilities of the tool]` 
- [ ] The tool claims the function `ANALYSIS`
  <!-- ANALYSIS - Tools that can analyze CycloneDX BOMs. -->
  - Reasoning: `[Summarize the analysis capabilities of the tool]` 

### AI Tool Disclosure

- [ ] My contribution does not include any AI-generated content
- [ ] My contribution includes AI-generated content, as disclosed below:
  - AI Tools: `[e.g. GitHub CoPilot, ChatGPT, JetBrains Junie etc.]`
  - LLMs and versions: `[e.g. GPT-4.1, Claude Haiku 4.5, Gemini 2.5 Pro etc.]`
  - Prompts: `[Summarize the key prompts or instructions given to the AI tools]`
