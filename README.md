# Mastermind Security Design for Gemini CLI

Mastermind Security Design (MSD) is physical security design software from Mastermind Security Solutions Ltd. This extension connects the Gemini CLI to the MSD MCP server, so you can design and check a security system from the command line.

## What you can do

- Create a project from a floor plan (PNG or JPG, a PDF page, DXF line geometry, a street map or a site width and depth).
- Place and edit CCTV cameras, then run a coverage check against the IEC 62676-4:2025 pixel-density levels and read back the gaps.
- Add access control, intruder detection, cables, network and storage, hostile-vehicle lines, offshore areas and a monitor wall.
- Export the PDF design report, the DXF drawings, an IFC4 model, the spreadsheet schedules, a proposal and the `.msdz` project file. The DXF and IFC exports let designers carry on in AutoCAD and Revit.

MSD does every calculation. Every result is a draft for a competent security designer to review. It is not a certified design.

## Install

```bash
gemini extensions install https://github.com/Sambort/mastermind-security-design-gemini
```

Then start the Gemini CLI and run `/mcp auth msd` to sign in to MSD in your browser.

## Before you connect

- You need an MSD account on the Professional, Team or Enterprise plan. API and MCP access is not part of the Free plan.
- An owner or admin must turn on **Allow AI agents** in MSD under Settings > AI agents.
- At sign-in you choose the workspace and the scopes: Read, Design and Export. A connection can never do more than your own role allows.

## Connect without the extension

Add this to your Gemini CLI `settings.json`:

```json
{
  "mcpServers": {
    "msd": { "url": "https://mastermindsecuritydesign.com/mcp", "type": "http" }
  }
}
```

## Links

- Documentation: https://mastermindsecuritydesign.com/docs/ai-agents/
- Privacy Notice: https://mastermindsecuritydesign.com/legal/privacy/
- Terms of Service: https://mastermindsecuritydesign.com/legal/terms/
- Support: support@mastermindsecuritydesign.com

AutoCAD and Revit are registered trademarks of Autodesk, Inc. MSD is not affiliated with Autodesk.
