---
sidebar_position: 1
slug: "mcp-client"
sidebar_label: "McpClient"
---

import { Image, Video } from '@site/src/components/custom';

# MCP client

- This component manages a one-to-one connection with an MCP server to request data, tools and prompts
- This node will interact with configured AI server and MCP server and generate response

## Configuration
1. Drag and drop the **MCP CLT** node from the left panel on design canvas.

<Image src="/img/Core Development/AI/mcpClient/element.png" alt="MCP CLT" />

2. Open the configuration panel by clicking the **MCP CLT** node.

<Image cls="border mb-2" src="/img/Core Development/AI/mcpClient/config.png" alt="MCP CLT Configuration" />

<table>
    <thead>
        <tr>
            <th>Fields</th>
            <th>Description</th>
            <th>Example</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Enable reasoning logging</td>
            <td>This will attach the thinking logic of a thinking LLM model to the repsonse</td>
            <td></td>
        </tr>
        <tr>
            <td>Model</td>
            <td>The LLM model datasource configured. Refer <a href="/Core Development/Property Config/Connection Properties/chat-ai-properties" target="_blank"> CHAT AI datasource configuration</a></td>
            <td>ollamads</td>
        </tr>
        <tr>
            <td>Servers</td>
            <td>MCP servers datasource configured</td>
            <td>mcptools</td>
        </tr>
        <tr>
            <td>Tool Context</td>
            <td>Additional data that can be passed the tool directly</td>
            <td>key: username, value: $REQUEST_PARAMS.username</td>
        </tr>
        <tr>
            <td>Prompt</td>
            <td>The prompt that will be passed by the MCP client</td>
            <td>$REQUEST_PAYLOAD</td>
        </tr>
        <tr>
            <td>Output</td>
            <td>Stores repsonse of the MCP client</td>
            <td>clientO</td>
        </tr>
    </tbody>
</table>
