# README --- Extended n8n Workflow with MCP Servers

## Overview

This workflow is an extension of an existing n8n automation.\
The main goal of this update is to integrate **MCP Servers** for Google
Calendar and Gmail, enabling seamless interaction between n8n and Claude
Desktop via defined route handlers.

## New Features Added

### 1. MCP Server Integration

The workflow now includes: - **MCP Server for Google Calendar** - **MCP
Server for Gmail**

These servers allow the assistant (Claude Desktop) to perform actions
such as: - Reading or sending emails - Creating or listing Google
Calendar events - Fetching schedules or metadata

### 2. Claude Desktop Route Configuration

Inside Claude Desktop, custom routes were configured to consume the MCP
Server actions.\
This enables Claude to request operations like: -
`calendar.listEvents` - `calendar.createEvent` - `gmail.readMail` -
`gmail.sendMail`

### 3. Workflow Logic

1.  **Trigger**\
2.  **MCP Server Call (Calendar/Gmail)**\
3.  **Data Handling**\
4.  **Final Output**

## Requirements

-   n8n installed (local or cloud)
-   MCP Server instance running
-   Claude Desktop with custom routes
-   Valid Google API credentials

## How to Use

1.  Import the workflow JSON into n8n.\
2.  Start your MCP Servers.\
3.  Verify route configuration in Claude Desktop.\
4.  Run the workflow.

## Notes

-   This workflow is a simple integration layer between n8n and Claude.

## Made with 💜 by Anselmo
