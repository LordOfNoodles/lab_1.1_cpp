---
featureId: mcp-prompts-resources-sampling
description: Visual Studio now supports MCP prompts, resources, and sampling to enhance your Copilot experience by connecting to your engineering stack.
thumbnailImage: ../media/mcp-new-image.png
title: MCP Prompts, Resources, and Sampling
area: GitHub Copilot

---


We are excited to announce that Visual Studio now supports MCP prompts, resources, and sampling to enhance your Copilot experience by bringing in more context from your engineering stack.

### MCP Prompts and Prompt Templates
The Model Context Protocol provides a standardized way for servers to expose prompt templates to clients. MCP Prompts allow servers to provide structured messages and instructions for interacting with language models that are catered to the use case and content of the server in question, guaranteeing that you will get the best responses for a certain task. Visual Studio now allos you to discover available prompts, retrieve their contents, and provide arguments to customize them.

 To reference any prompts that may come from an MCP server, you can locate them using the "+ Reference" button in chat, and then selecting the "Prompts" option, and then selecting "MCP prompts" from the flyout. 

![Mcp Prompttemplates](../media/mcp-prompttemplates.png)

From there, you will be presented with a modal dialog that allows you to select the prompt you would like to use. You can then click, "Insert Prompt" to include the text from this prompt in chat.

![Mcp Prompts Menu](../media/mcp-prompts-menu.png)

Some MCP prompts will have arguments that you can fill in to customize the prompt for your specific needs. These are known as prompt templates. If you select a prompt in the modal dialog that contains arguments, you will be able to specify those values before you insert the prompt into chat. 

![Mcp Prompt Templates](../media/mcp-prompt-templates.png)

### MCP Resources and Resource Templates
Model Context Protocol (MCP) also provides a standardized way for servers to expose resources to clients. Resources allow servers to share data that provides context to language models, such as files, database schemas, or application-specific information. Each resource is uniquely identified by a URI. This allows you to get even more out of your MCP servers, and pull in context that is related to them directly in the IDE.

To use any MCP resources that might be available to you, you can reference them in Copilot chat in the same way you would reference any other piece of context, such as a file: with a hashtag (#) followed by the resource URI. 

![Mcp Resources](../media/mcp-resources.png)

Just like with prompts, MCP resources can also have arguments that you can fill in to customize the resource for your specific needs. These are known as resource templates. If a server in question has resource templates that you would like to take advantage of, you can configure them using the "+ Reference" button in chat, and then selecting the new "MCP resource" option from the menu. 

![Mcp Resourcetemplates 1](../media/mcp-resourcetemplates-1.png)

From there, you will be presented with a modal dialog that allows you to select the resource template you would like to use, and fill in any arguments that it might have. Once you are done, you can click "Add Resource" to make this MCP resource referenceable in chat just like any other MCP resource, as described above. 

![Mcp Resourcetemplates 2](../media/mcp-resourcetemplates-2.png)

### MCP Sampling
Sampling in MCP allows servers to implement agentic behaviors, by enabling LLM calls to occur nested inside other MCP server features. This feature in the Model Context Protocol spec allows an MCP server to make a request of an LLM, rather than the typical workflow of an LLM requesting content or information from an MCP server. Visual Studio now supports just that, and allows your MCP servers to go a level deeper to perform more complex tasks on your behalf (all with your permission, of course!). 

There is nothing to configure to take advantage of sampling, as long as your MCP server supports it, Visual Studio will too. If Copilot determines that a request that you send would benefit from a sampling call, you will first see a dialog, containing all details of the request, and asking you to confirm the sampling call before anything happens behind the scenes.

### Want to try this out?
Activate GitHub Copilot Free and unlock this AI feature, plus many more.
No trial. No credit card. Just your GitHub account. [Get Copilot Free](https://github.com/settings/copilot).
