---
sidebar_position: 1
slug: "private-ai"
sidebar_label: "PrivateAI"
---

import { Image, Video } from '@site/src/components/custom';

# Private AI

- This component lets user to call any external or internal AI server using REST call.
- This lets user flexibility to interchange the server details while calling the service.

## Configuration
1. Drag and drop the **PrivateAI** node from the left panel on design canvas.

<Image src="/img/Core Development/AI/privateAI/element.png" alt="Private AI" />

2. Open the configuration panel by clicking the **PrivateAI** node.

<Image cls="border mb-2" src="/img/Core Development/AI/privateAI/config.png" alt="Private AI Configuration" />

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
            <td>Enable Retry</td>
            <td>Allow the component to retry request for specified number of times with time interval until it fails</td>
            <td>Maximum attempts: 3, Interval: 1000(ms)</td>
        </tr>
        <tr>
            <td>method</td>
            <td>REST method that will be the part of the request</td>
            <td>POST</td>
        </tr>
        <tr>
            <td>Protocol</td>
            <td>REST protocol of the server</td>
            <td>https</td>
        </tr>
        <tr>
            <td>Port</td>
            <td>Port of the server</td>
            <td>443</td>
        </tr>
        <tr>
            <td>Domain</td>
            <td>Domain name or the ip address of the server</td>
            <td>ollama.com</td>
        </tr>
        <tr>
            <td>Basepath</td>
            <td>Endpoint at which the server provide access to</td>
            <td>/api/generate</td>
        </tr>
        <tr>
            <td>Connection Timeout (ms)</td>
            <td>The connection time out value in milli seconds</td>
            <td>60000</td>
        </tr>
        <tr>
            <td>Read Timeout (ms)</td>
            <td>The Read time out value in milli seconds</td>
            <td>60000</td>
        </tr>
        <tr>
            <td>Input</td>
            <td>The payload that will be sent in the request to AI server</td>
            <td>$REQUEST_PAYLOAD</td>
        </tr>
        <tr>
            <td>Output</td>
            <td>Stores the response</td>
            <td>ai_callO</td>
        </tr>
        <tr>
            <td>Additional request paramters</td>
            <td>Headers, request parameters and query parameters that can be passed along with the request</td>
            <td>Key value pairs</td>
        </tr>
    </tbody>
</table>
