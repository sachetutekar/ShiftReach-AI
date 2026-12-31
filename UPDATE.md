# ShiftReach AI v1.4 · PyCharm update

## Existing v1.3 project

Stop the app and back up any local edits. The update archive contains changed files and merges into your current project. Preserve the existing data directory. Extract to a separate folder and use PyCharm's file comparison if you customized any of the files.

In PyCharm Terminal, open the folder containing app.py, web and data. On macOS, with the update in Downloads, run the following.

```bash
python3 -m zipfile -e ~/Downloads/ShiftReachAI-v1.4-Update.zip .
python3 -m unittest discover -s tests -v
python3 app.py
```

On Windows, use `py -3` for Python and `"$HOME/Downloads/ShiftReachAI-v1.4-Update.zip"` as the archive path. If your browser shows an older layout, hard refresh with Cmd+Shift+R on a Mac or Ctrl+Shift+R on Windows.

## Fresh installation

Extract the full USA archive into a new directory and open the inner ShiftReachAI folder in PyCharm. Use a Python 3.10+ interpreter. Run app.py directly.

## Verify the layout

1. Simulator has both time fields. Enter the working hours once and run the simulation.
2. Open Workforce. Check that the active hours appear in the subtitle, the recommendation and comparison are first and the map and percentage summary are absent. Test a shift, then review Impact analytics and Risk analytics.
3. Open Location Intelligence. The active shift appears in the subtitle. The location scores and interactive site map remain available.
4. Return to Simulator to enter a different start or end time. If a time was cleared before leaving Simulator, the comparison tabs use the most recent valid shift. Demo example and Reset can also load a preset.

The package includes the current [README](README.md), [technical methods](METHODS.md), [demo walkthrough](INTERVIEW.md) and [GitHub instructions](GITHUB.md). No new data download or dependency is required.
