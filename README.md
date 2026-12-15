# Postgres-Inspector

Postgres-Inspector is an MCP used not only to query data from your database, but also to export schemas and export the contents of each table as a .csv file.

## How to Use the MCP

1. Download it to your local computer.

2. Set up a venv first, then run:

```
  pip install -r requirements.txt
```

3. Integrate it with your AI Agent Tools. Here are the instructions for now. for example, I'll used antigravity as a harness tool that i used : 

```
{
  "mcpServers": {
    "postgres-inspector": {
      "args": ["<folder_path>/server.py"],
      "command": "<folder_path>/.venv/bin/python"
    }
  }
}
```

4. Create a .env file in the folder. As a guide, fill in the following fields, such like **DB_HOST**, **DB_PORT**, **DB_USER**, **DB_PASSWORD**, **DB_NAME**, **DB_SSLMODE**
