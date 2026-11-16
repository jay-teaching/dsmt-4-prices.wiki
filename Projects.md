# Projects

## Introduction

This page describes six projects. Choose whichever suits you best, and work on your own or in a small group. Each project has its own repository, which you should open in a Codespace in the same way as the demo repository.

Each project is split into stages which build on one another. The stages are deliberately open-ended: there is no single right answer, and you don't need to finish every stage. Each project ends with some suggestions for further work, if you get through all the stages.

In every project you will build up the pieces we saw in the demo: an instructions file, slash commands, skills, hooks and MCP servers. At each stage, think about what Copilot did well, what it got wrong, and whether the change you made helped. You may find it useful to keep notes as you go, as we will finish the day by asking each group to share one thing that worked and one thing that didn't.

The last stage of Projects 2a to 5 asks you to give Copilot one larger job in a single prompt. Let it work without stepping in unless it gets stuck, and watch whether it uses what you have set up: does it follow your `AGENTS.md`, load your skills and run the tests? When it has finished, review the whole change before you keep it, and note which parts of your setup helped and what it still got wrong.

At the moment, each new chat needs the MCP server refreshed before Copilot can see it: turn the server off and on again in the chat's tools list, then select **Restart** above it in `.vscode/mcp.json`.

| Project | Repository |
|---|---|
| [1. Protein Interactions from the Literature](#project-1-protein-interactions-from-the-literature) | [ImperialCollegeLondon/protein-interactions](https://github.com/ImperialCollegeLondon/protein-interactions) |
| [2a. Cleaning Protein Structure Files](#project-2a-cleaning-protein-structure-files) | [ImperialCollegeLondon/pdb-cleaning](https://github.com/ImperialCollegeLondon/pdb-cleaning) |
| [2b. Cleaning Weather Station Records](#project-2b-cleaning-weather-station-records) | [ImperialCollegeLondon/uk-weather-stations](https://github.com/ImperialCollegeLondon/uk-weather-stations) |
| [3. UK Top Ten Singles](#project-3-uk-top-ten-singles) | [ImperialCollegeLondon/uk-top-ten](https://github.com/ImperialCollegeLondon/uk-top-ten) |
| [4. Looking After a Repository](#project-4-looking-after-a-repository) | [ImperialCollegeLondon/rainfall](https://github.com/ImperialCollegeLondon/rainfall) |
| [5. Your Own Research](#project-5-your-own-research) | Your own |

## Project 1: Protein Interactions from the Literature

Researchers often need to collect facts which are spread across many papers, such as which proteins regulate each other. In this project you will set up Copilot to record protein interactions from paper abstracts, such as "MDM2 inhibits p53", and find out how far you can trust the results.

The repository contains a list of papers on the regulation of p53, an MCP server which lets Copilot search Europe PMC and read abstracts, and two scripts: one which compares two tables of interactions, and one which checks that each piece of evidence really appears in the abstract it came from. The `README.md` file explains how to use them. You may choose your own topic instead of p53, such as the exposures and outcomes reported in public health studies.

**Stage 1.** Set up a way to find and read the abstracts without leaving VS Code, using the MCP server to retrieve them. Abstracts belong to their publishers, so don't commit them.

**Stage 2.** Choose three abstracts and record the interactions in them by hand, in `tables/answer_key.csv`. This table will be your answer key for the rest of the project. Then, in a new chat, ask Copilot to record the interactions from the same three papers in `tables/copilot.csv`, and to compare its table with yours using `tools/compare.py`. Look in particular at:

* negative results, such as "did not inhibit"
* the direction of an interaction: which protein acts on which
* different names for the same protein, such as p53 and TP53
* interactions in other species
* interactions the authors only suggest, rather than show

**Stage 3.** Write an `AGENTS.md` file setting out the rules for recording interactions: which interaction types are allowed, what counts as evidence, how to name proteins, and what should never be recorded. Repeat Stage 2 in a new chat and compare the results again.

**Stage 4.** Create a slash command, such as `/curate <PMID>`, which records the interactions from one paper and adds them to a table. Then write a skill which Copilot loads whenever it needs to name a protein, which converts common names to official gene symbols. You might also write a skill which explains each type of interaction, with examples.

**Stage 5.** Add a hook which runs `tools/check_evidence.py` every time Copilot finishes, so that any row whose evidence can't be found in the abstract is caught straight away. Think about what else could be checked automatically, and add it to the hook. You can ask Copilot to write the checks for you.

**Stage 6.** Use Copilot to record the interactions from 20 or more abstracts, then check a random sample of five of them by hand. Does Copilot make more mistakes as the batch gets bigger? Would you trust a table of 1,000 papers made in this way?

If you finish early, you could:

* create a custom agent which can only read files, and ask it to check each row of a table against its abstract
* compare the results from two different models
* write an MCP server for [STRING](https://string-db.org), and use it to check your table against known interactions
* write a skill which draws a table of interactions as a network in a consistent style

## Project 2a: Cleaning Protein Structure Files

The Protein Data Bank holds the 3D structures of over 200,000 proteins and other molecules. Its files are used throughout structural biology, but the older PDB format is a fixed-column text format from the 1970s, and real files contain many details which a simple reader gets wrong. In this project you will use Copilot to write a reader and a set of cleaning steps for these files, using tests and hooks to check its work.

The repository contains five structure files, chosen because each one contains something different, and a description of the format in `README.md`. It contains no code.

**Stage 1.** Ask Copilot to write a function which reads the `ATOM` and `HETATM` records of a PDB file into a pandas DataFrame, with tests. Try it on all five files and compare what you get with the files themselves. You might ask Copilot to explain the file to you before you start. Record what you learn about the files in `AGENTS.md`.

**Stage 2.** Decide what a "clean" structure should look like for a simple analysis, such as working out the distance between two residues, and write the cleaning steps with Copilot. You will need to decide, for example, what to do with:

* atoms that have more than one position
* files that contain several models of the same protein
* water molecules and ligands
* hydrogen atoms
* modified amino acids, such as selenomethionine
* residues that are missing from the structure

Write your decisions down as a skill, so that Copilot follows them whenever it works with structures. Biopython can read PDB files too: you can use it to check your results, but not to replace your own reader.

Before you commit the cleaning steps, read the changes yourself, then ask Copilot in a new chat to review them against your skill and `AGENTS.md`. Did it find anything you missed?

**Stage 3.** Add a hook which runs the tests, `ruff` and `mypy` every time Copilot finishes. Add a test which fails if any file in `data/raw` has been changed, and think about other mistakes which a hook could catch.

**Stage 4.** Write an MCP server which can download any structure from the Protein Data Bank by its ID and return a summary of it, using your reader and cleaning steps. Then ask Copilot questions about structures you didn't download yourself.

**Stage 5.** In a new chat, give Copilot one larger job in a single prompt, as described in the introduction, such as "Write a command-line tool which takes any PDB ID, downloads the structure, cleans it and prints a short summary."

If you finish early, you could:

* write a reader for the newer mmCIF format, using `2G5C.cif`, and check that it gives the same result as the PDB file
* add the `REMARK 465` records to your skill, so that Copilot reports missing residues whenever it summarises a structure
* write a slash command which produces a short report on any structure
* compare your reader's results with Biopython's for many structures, using your MCP server

## Project 2b: Cleaning Weather Station Records

The Met Office publishes monthly records for 37 UK weather stations, some going back to the 1850s: temperature, frost, rainfall and sunshine. The files are easy to read, but they were written for people rather than programs, and they have changed over the years as stations moved, instruments were replaced and sites closed. In this project you will use Copilot to write a reader and a set of cleaning steps for these files, using tests and hooks to check its work.

The repository contains the files for eight stations, chosen because each one is different in some way, and a short description of the data in `README.md`. It contains no code.

**Stage 1.** Ask Copilot to write a function which reads one station file, such as `heathrowdata.txt`, into a pandas DataFrame, with one row for each month, with tests. Then try the function on the other seven, and compare what you get with the files themselves. Record what you learn about the files in `AGENTS.md`.

**Stage 2.** Decide what a "clean" record should look like for a simple analysis, such as comparing summer temperatures at each station over time, and write the cleaning steps with Copilot. You will need to decide, for example, what to do with:

* values which are estimated, missing or provisional
* sunshine measured with two different kinds of instrument
* stations which moved, or closed
* months which are missing altogether

Write your decisions down as a skill, so that Copilot follows them whenever it works with station records.

Before you commit the cleaning steps, read the changes yourself, then ask Copilot in a new chat to review them against your skill and `AGENTS.md`. Did it find anything you missed?

**Stage 3.** Add a hook which runs the tests, `ruff` and `mypy` every time Copilot finishes. Add a test which fails if any file in `data/raw` has been changed, and think about other mistakes which a hook could catch.

**Stage 4.** Write an MCP server which can download the record for any of the 37 stations from the [Met Office](https://www.metoffice.gov.uk/research/climate/maps-and-data/historic-station-data) and return a summary of it, using your reader and cleaning steps. Then ask Copilot questions about stations you didn't download yourself.

**Stage 5.** In a new chat, give Copilot one larger job in a single prompt, as described in the introduction, such as "Work out how much warmer each station has been since 1991 than it was from 1961 to 1990, and draw a chart of it."

If you finish early, you could:

* use your MCP server to fetch all 37 stations, and check that your reader and tests cope with every one
* add a check to your hook which fails if the clean table has a different number of months from the raw file
* write a slash command which produces a short report on any station
* write a skill for making charts in a consistent style, and use it for the chart in Stage 5

## Project 3: UK Top Ten Singles

Wikipedia has a page for every year listing the singles which reached the top ten of the UK Singles Chart. The pages are easy to read, but turning them into a clean table takes some care. In this project you will use Copilot to turn eleven years of pages into one clean table, and then use it to answer questions about the charts.

The repository contains the pages for 2015 to 2025 as they were downloaded, in `data/raw`. Have a look at a couple of them in a web browser before you start.

**Stage 1.** Ask Copilot to read the pages into one table, with one row for each single in each year. Then look carefully at the result. You will need to decide what to do with things like:

* footnote markers and symbols in titles and artist names
* numbers with extra symbols, and rows which are empty or only partly filled
* tables which have a different number of columns in different years
* singles which appear in two years' pages because they were in the top ten over New Year
* singles which left the top ten and came back later

Write your decisions in `AGENTS.md`, along with what the columns of the clean table mean.

**Stage 2.** Split each artist credit into the main artist and any featured artists. Credits are written in many ways, such as "featuring", "&", "X", "with" and commas, and some band names contain these too: "Jax Jones & Years & Years" is two artists, not three. Write the rules in a skill, with a list of exceptions, so that Copilot follows them whenever it deals with artist names. Ask Copilot to write tests for the difficult cases, and check that each test expects the right answer.

**Stage 3.** Use the clean table to answer some questions, such as:

* Which artists had the most top-ten singles between 2015 and 2025?
* Which singles stayed in the top ten the longest?
* Has the time singles spend in the top ten changed over the years?
* How many top-ten singles were collaborations each year?

Create a slash command which answers questions like these from the clean table, and a hook which runs your tests every time Copilot finishes.

**Stage 4.** Write an MCP server which looks up artists in [MusicBrainz](https://musicbrainz.org/doc/MusicBrainz_API), an open music database, to find out, for example, where each artist is from. Use it to answer a question the Wikipedia pages can't, such as the share of top-ten singles by UK artists each year. MusicBrainz asks you to make no more than one request per second, and to identify your program in the `User-Agent` header.

**Stage 5.** In a new chat, give Copilot one larger job in a single prompt, as described in the introduction, such as "Go from the raw pages to a chart of how many top-ten singles were collaborations each year, with a script someone else could re-run."

If you finish early, you could:

* add the pages for earlier years, and check your reader still works
* write a skill for making charts in a consistent style, and use it to chart how the top ten has changed
* find out which artists MusicBrainz couldn't match, and add the fixes to your artist-name skill

## Project 4: Looking After a Repository

Much of the work of keeping research software in good shape happens around the code: following the project's conventions, keeping track of issues, reviewing changes and making releases. In this project you will set Copilot up to do this work for the `rainfall` package.

Open a Codespace on `ImperialCollegeLondon/rainfall` with the button in its README. You don't need to fork it until you want to push changes, in Stage 3. The repository's conventions are in `CONTRIBUTING.md`, it already has a GitHub Actions workflow which runs its checks, and there are some open issues.

**Stage 1.** Write an `AGENTS.md` file from `CONTRIBUTING.md`, setting out the conventions Copilot must follow, and a hook which runs the checks from `CONTRIBUTING.md` every time Copilot finishes. Test your setup by asking Copilot, in a new chat, for a small new feature, such as the date of the driest day, and check whether it followed every convention.

**Stage 2.** Create a `/triage` command which reads an issue and works out whether the problem is real, which code it involves, and what a fix would need, without changing any files. Copilot can read the issues on the original repository itself, through GitHub's MCP server.

**Stage 3.** Fix one of the issues on a new branch, following the conventions in `CONTRIBUTING.md`, and record the use of AI in your commits with an `Assisted-by:` trailer. Write a skill which Copilot uses to write pull request descriptions. When you push, accept GitHub's offer to create a fork, switch on Actions in your fork's Actions tab, and open a pull request against your fork rather than the original repository. Check that the workflow runs on it.

**Stage 4.** Review the pull request yourself on GitHub, then ask Copilot in a new chat to review it against `CONTRIBUTING.md`. Merge it when you are happy with it.

**Stage 5.** Create a `/release` command which prepares a new release, and a second workflow which creates a GitHub release whenever a version tag is pushed. Make a release of your fork.

**Stage 6.** In a new chat, ask Copilot to take a second issue from start to finish, as described in the introduction: triage it, fix it on a branch and open a pull request, using the commands, skills and hook you have built. Review the pull request before you merge it.

If you finish early, you could:

* create a `/changelog` command which writes the `CHANGELOG.md` line for a change
* write a skill for writing commit messages which follow `CONTRIBUTING.md`, including the `Assisted-by:` trailer
* write a custom agent which reviews pull requests against `CONTRIBUTING.md` but can't change any files

## Project 5: Your Own Research

In this project you will set up Copilot for a project you are working on, and test whether it makes a difference. You can use your own repository or analysis folder, or a public repository from your field. Don't use personal or sensitive data, or anything you aren't allowed to share with an external service.

**Stage 1.** Without any instructions file, ask Copilot what the project does and how to run it, and then give it one real task. Write down everything it got wrong or had to guess.

**Stage 2.** Write an `AGENTS.md` file which fixes the problems you found, and repeat the task in a new chat. Read every change Copilot makes before you keep any of it.

**Stage 3.** Create a slash command for a task you do often, such as setting up a new experiment, making a figure for a paper or running an analysis. Then write a skill containing knowledge from your field which Copilot would not otherwise have, such as the quirks of an instrument, your group's choice of statistical tests, or how to submit jobs to the HPC.

**Stage 4.** Think about what should never happen in your project, such as overwriting raw data, committing large files or changing a random seed, and add a hook which catches it.

**Stage 5.** Connect Copilot to a tool you use, through an existing MCP server (for example for Zotero, SQLite or Jupyter) or one you write yourself.

**Stage 6.** Give Copilot a larger task from your own work, one which would take you an hour or more, in a single prompt, as described in the introduction.

If you finish early, you could:

* package your setup as a plugin to share with your group
* repeat the task from Stage 1 several times, with and without your setup, and compare the results
