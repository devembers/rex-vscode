<p align="center">
  <a href="https://devembers.com">
    <img src="resources/rex-icon-128.png" alt="Rex" width="80" />
  </a>
</p>

# Rex — API Client

Build and test API requests in VS Code. Paste a cURL command, edit its parameters, and compare the response with the request in the same editor.

![Rex showing a JSON request and the resulting 201 Created response side by side](resources/screenshots/post-body.png)

## Send your first request

1. Open **Extensions** and search for `DevEmbers.rex-api-client`, or install the extension from a VSIX file.
2. Run **Rex: Open API Client** from the Command Palette.
3. Choose a method and enter the URL. You can also paste a cURL command into the URL field.
4. Press **Send**. The response shows the HTTP status, elapsed time, payload size, and detected format.

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Open Rex | `Cmd+Shift+R` | `Ctrl+Shift+R` |
| Send request | `Cmd+Enter` | `Ctrl+Enter` |
| Save request | `Cmd+S` | `Ctrl+S` |
| Resize a focused divider | Arrow keys | Arrow keys |

## Inspect the query before sending

Use **Params** to enter key and value pairs or choose **Bulk Edit** to paste multiple rows. Uncheck a row to leave it out of the request. **Encoded query** shows how Rex encodes the enabled parameters. Use **Copy query** to reuse the string elsewhere.

![Enabled parameters, their encoded query, and a JSON response](resources/screenshots/main-view.png)

## Adjust the workspace

Rex opens the request and response side by side in wide editors and stacks them in narrower ones. Use the layout button next to the environment selector to switch views. Drag the divider to resize the panes, or double-click to reset it. **Expand response** gives the entire area to the response while keeping the URL and Send button in reach.

![Request headers alongside the response headers](resources/screenshots/headers.png)

## Organize requests

Save a request to a collection from the active tab. The amber dot marks unsaved changes. Use the **Rex** activity bar to reopen requests, browse history, compare two responses, or build chains of dependent requests.

![Rex sidebar with the User Service and Auth collections expanded](resources/screenshots/collections.png)

## Configure authentication and environments

Choose **Auth** to configure Bearer, Basic, API Key, OAuth 2.0, AWS Signature V4, or Digest authentication. Manage environments from the gear beside the environment selector and reference variables with `{{variable}}`.

![OAuth configuration and a sample JSON response](resources/screenshots/auth.png)

## More tools

- Write JSON, raw text, form data, URL-encoded, or GraphQL request bodies.
- Inspect formatted responses, raw data, headers, images, binary data, and server-sent events.
- Use JavaScript for pre-request scripts and tests, then check the **Tests** tab.
- Browse OpenAPI and Swagger documentation, generate code snippets, and import Postman collections or HAR files.

## Storage and license

Rex stores requests and history in VS Code storage. The screenshots above use sample requests and simulated responses.

Built by [DevEmbers](https://devembers.com) under the [Elastic License 2.0](LICENSE).
