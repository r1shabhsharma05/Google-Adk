# Expense Tracker MCP Server

A local MCP server for expense tracking, from campusx-official/expense-tracker-mcp-server.

Tools for an AI client (Claude Desktop, Cursor, VS Code):
- add_expense(date, amount, category, subcategory, note)
- list_expenses(start_date, end_date)
- summarize(start_date, end_date, category)
- Resource: expense://categories

Expenses are stored locally in expenses.db (SQLite), created automatically on first run.

## Run

```powershell
py -3.11 -m pip install fastmcp
py -3.11 main.py
```

The server speaks MCP over stdio, so it shows no web page. Connect it from an MCP client; in VS Code use the Start button in .vscode/mcp.json.
