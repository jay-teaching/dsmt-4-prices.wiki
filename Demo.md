# Demo: customising Copilot

Five short demos on the `prices` repository, about 10 minutes each. Copy prompts and files from the boxes on this page with the copy button in their top-right corner.

## Before you start

1. Make your own copy of the repository with **Use this template**, then open it in a Codespace.
2. In the Chat view, set the **Session Target** picker to **Copilot**, and select **Sign in** if the chat shows it.
3. Make sure **Agent** is selected in the dropdown in the chat box.

**New chat** means select **+** at the top of the Chat view first, so the agent starts with no memory of earlier chats.

To create a file in a folder that doesn't exist yet, select **New File** in the Explorer and type the whole path, for example `.github/skills/data-report/SKILL.md`. VS Code creates the folders.

**Discard** means select **Discard All Changes** in the Source Control view. It throws away everything you haven't committed, so commit the files you want to keep first.

## 1. Instructions

`AGENTS.md` is read at the start of every chat, by Copilot, Claude Code, Codex and many other agents.

1. **New chat.** With no `AGENTS.md`, ask:

   ```text
   Plot the stock prices of the three stocks in this repo since 2024.
   ```

   Note where it saved the chart and its code, and how it shows Unilever, which is priced in pence, next to Apple and NVIDIA, which are priced in dollars.

2. **Discard** the changes.

3. Create `AGENTS.md`, and commit it:

   ```markdown
   # AGENTS.md

   Daily stock prices from Yahoo Finance, and a small package in `src/prices/` to load them.

   ## Data

   - Files in `data/raw/` are as downloaded. Never edit, rename or overwrite them.
   - `ULVR.L` is quoted in pence, the US stocks in dollars. Unless asked otherwise, a plot of multiple stocks should be useful for comparison: put them on one chart, each as a percentage change from the same start date.
   - New York and London have different holidays, so the files don't have the same dates. Never make up prices for missing days: plot each stock on its own dates.

   ## Where things go

   - Save charts to `figures/`, and the code that makes them to `scripts/`, so anyone can re-run it.

   ## Checks

   - Run `uv run python -m pytest` after any change.
   ```

4. **New chat.** Ask the same question again:

   ```text
   Plot the stock prices of the three stocks in this repo since 2024.
   ```

   This time the code goes in `scripts/`, the chart goes in `figures/`, and all three lines start from the same point.

5. **Discard** the changes.

## 2. Slash commands

A skill is a folder with a `SKILL.md` file, in the open [Agent Skills](https://agentskills.io/specification) format. You can run one yourself by typing `/` and its name.

1. Create `.github/skills/data-report/SKILL.md`, and commit it:

   ```markdown
   ---
   name: data-report
   description: Summarise a raw price file - dates, gaps, missing values and the largest daily changes.
   argument-hint: <ticker, for example ULVR.L>
   disable-model-invocation: true  # only runs when you type /data-report
   ---

   # Data report

   Report on the raw price file for the ticker you were given. Don't change any files.

   1. Load it with `prices.load_prices`.
   2. Report, as a short table:
      - the first and last date, and the number of rows
      - the lowest and highest `Close`
      - missing values in each column
      - trading days in the other tickers' files that are missing from this one
      - the three largest daily percentage changes in `Close`, up or down, with their dates
   3. End with one line on anything to watch for before using the data.
   ```

2. **New chat.** Type:

   ```text
   /data-report ULVR.L
   ```

## 3. Skills the agent loads itself

The agent compares your request with each skill's description, and loads the skill when they match.

1. Create `.github/skills/charts/SKILL.md`, and commit it:

   ```markdown
   ---
   name: charts
   description: House style for charts of the price data. Use whenever making a chart or figure.
   user-invocable: false  # the agent loads it; it isn't a / command
   ---

   # Charts

   1. Plot the percentage change in `Close` from the first date in the chart.
   2. One line per ticker, in these colours: AAPL `#555555`, NVDA `#76B900`, ULVR.L `#1F36C7`.
   3. A title saying what is shown and the date range. Label the y axis "Change since first day (%)".
   4. A note in the bottom corner: "Source: Yahoo Finance".
   5. Save to `figures/` as a PNG at 150 dpi. Don't call `plt.show()`.
   ```

2. **New chat.** Without mentioning the skill, ask:

   ```text
   Make a chart of Unilever against Apple for 2025.
   ```

3. Check that it read `SKILL.md` (the chat lists the files it reads), then **discard** the changes.

## 4. Hooks

A hook runs a command at a fixed point in every agent session, whether or not the agent follows its instructions. The tests include a check that the files in `data/raw/` haven't changed.

1. Create `.github/hooks/tests.json`, and commit it. It runs the tests every time the agent finishes. If any fail, the output is saved to `failing-tests.txt`; if they all pass, the file is deleted:

   ```json
   {
     "version": 1,
     "hooks": {
       "agentStop": [
         {
           "type": "command",
           "bash": "uv run python -m pytest -q > failing-tests.txt 2>&1 && rm -f failing-tests.txt || true",
           "timeoutSec": 120
         }
       ]
     }
   }
   ```

2. Open `data/raw/ULVR_L.csv`, change any price, and save it.

3. **New chat.** Ask:

   ```text
   What was Unilever's highest closing price in 2025?
   ```

   When the agent finishes, `failing-tests.txt` appears: the raw data has been edited.

4. **Discard** the changes.

## 5. MCP

An MCP server gives the agent tools that reach outside the repository. This one fetches prices from Yahoo Finance, so the agent can look past the end of the data in `data/raw/`.

1. Create `market_data.py`:

   ```python
   """A small MCP server that fetches daily prices from Yahoo Finance."""

   import yfinance as yf
   from mcp.server import MCPServer

   mcp = MCPServer("market-data")


   @mcp.tool()
   def get_prices(ticker: str, start: str, end: str) -> str:
       """Return daily prices for a ticker between two ISO dates, as CSV.

       The end date is excluded. Prices are in the currency the stock trades in:
       pence for London tickers such as ULVR.L.
       """
       df = yf.download(ticker, start=start, end=end, auto_adjust=False,
                        multi_level_index=False, progress=False)
       if df.empty:
           return f"No data for {ticker} between {start} and {end}."
       return df.round(4).to_csv()


   if __name__ == "__main__":
       mcp.run()
   ```

2. Create `.vscode/mcp.json`:

   ```json
   {
     "servers": {
       "market-data": {
         "type": "stdio",
         "command": "uv",
         "args": ["run", "market_data.py"]
       }
     }
   }
   ```

3. Start the server with the **Start** action that VS Code shows above it in `.vscode/mcp.json`, and check it says **Running**.

4. **New chat.** At the moment, a new chat needs the MCP server refreshed before Copilot can see it: turn the server off and on again in the chat's tools list, then select **Restart** above it in `.vscode/mcp.json`. Then ask:

   ```text
   How have Unilever and Apple done since the start of this month? The data in the repo is out of date.
   ```

## Chris Cooling's talk

[Building an AI Workflow for Teaching Material Conversion (Imperial login required)](https://imperiallondon-my.sharepoint.com/:p:/g/personal/cmc310_ic_ac_uk/IQBhZDvoXJlHTI0odWBhITZJAWTvnWX-bJSRok5vkELMYBQ?e=IPZuoS)
