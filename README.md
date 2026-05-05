# Notion Spec Changes

When a Notion product spec is edited, it posts the diff, who changed it, and why — so design and eng stay aligned.

## Prerequisites
- A [Notion](https://notion.so) workspace with an internal integration that has read access to the spec pages or database you want watched
- A Slack workspace where you can install the agent's bot and invite it to one or more channels

<table>
  <tr>
    <td><strong>CHANNELS</strong></td>
    <td><code>slack</code> · <code>heartbeat</code> — every 10m</td>
  </tr>
  <tr>
    <td><strong>CONNECTORS</strong></td>
    <td><code>notion-mcp</code></td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <br />
      <a href="https://valet.dev/deploy?from=github.com/valet-agents/notion-spec-changes">
        <img src="https://raw.githubusercontent.com/valet-agents/notion-spec-changes/main/.github/deploy-button.svg" alt="Deploy Agent →" height="40" />
      </a>
      <br /><br />
    </td>
  </tr>
</table>
