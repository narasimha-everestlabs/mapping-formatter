# Class Mapping Formatter

A browser tool for building class mappings from VOC distributions. Paste the VOC counts for a conveyor, set a minimum count, and map every low-count class to one of the classes that's kept. The tool produces a ready-to-use mapping dict and an updated class distribution with percentages.

**Open the tool:** https://narasimha-everestlabs.github.io/mapping-formatter/

Nothing to install. It runs entirely in your browser, and no data is uploaded anywhere.

---

## Features

- **Paste straight from the sheet.** Title, conveyor, filter and header lines are skipped automatically. Counts with commas (`1,793,406`) are fine.
- **Minimum VOC count.** Picked up automatically from a `min voc count=10` line, or set by hand.
- **Kept classes map to themselves.** Any class at or above the minimum is kept as is.
- **Searchable targets for low-count classes.** Type part of a name (for example `PP5`) to find a kept class. Only kept classes can be chosen.
- **Pre-filled targets.** If the sheet's third column already names a kept class, it's used as the starting choice.
- **Bulk helpers.** *Suggest by name* picks the closest-named kept class, and *Fill rest with UNKNOWN* handles the remainder.
- **Mapping output** as a Python dict, JSON, or plain lines, with options for a variable name, quote style, trailing comma and sorting.
- **Distribution table** with #, Klass, VOC Count and Percentage, after or before mapping, with merged classes noted (for example `PAPER (included PAPER_BROWN & PAPER_BAG)`).
- **Remembers your work** in your browser between visits.

---

## How to use

1. Open the tool and make sure **From VOC counts** is selected.
2. Copy the VOC distribution from your sheet and paste it into **Input**.
3. Check the **Min VOC count**.
4. For each highlighted class below the minimum, choose a target class. Press **Enter** to move to the next row.
5. Copy the results:
   - **Output → Copy** for the mapping dict.
   - **Distribution → Copy table** for a table you can paste into Excel or Google Sheets.

To start on a new conveyor, click **Clear** and **Reset choices**.

### Example input

```
Class	VOC Count
		min voc count=10
PAPER	1,793,406	FALSE
PP5_CONTAINER	1,010	FALSE
UNKNOWN	161	FALSE
PP5_BOTTLE	3	PP5_CONTAINER
GLOVE	4	UNKNOWN
```

### Example output

```python
{
    "PAPER" : "PAPER",
    "PP5_CONTAINER" : "PP5_CONTAINER",
    "UNKNOWN" : "UNKNOWN",
    "PP5_BOTTLE" : "PP5_CONTAINER",
    "GLOVE" : "UNKNOWN"
}
```

### From a list mode

Switch to **From a list** to format a plain list instead. A single name (`PAPER`) maps to itself, and a row like `PA  9  UNKNOWN` maps the first column to the last, ignoring numbers.

---

## Data and privacy

Everything you paste stays in your own browser. The tool has no server and sends nothing over the network. Saved inputs and choices are stored only in the browser you use, so other people opening the link start with a blank tool.

---

## Updating the tool

The whole tool is the single file `index.html`. To update it, upload a new `index.html` to this repository (**Add file → Upload files**) and commit. The site at the link above updates within a couple of minutes. If you still see the old version, do a hard refresh with **Ctrl+Shift+R**.
