# Running the small scripts

The `.py` files are independent exercises, not a package. Run them from the repository root with the Python interpreter in the environment you created.

## Simple examples

Many core-language examples can be started directly:

```bash
python areaofCircle.py
python evenOdd.py
python Pythagorean.py
python bisection.py
```

Read the short source first: some examples define a function or class without calling it, while others print a result immediately.

## Examples that need local changes or input

| File | Current expectation |
| --- | --- |
| `read_File.py`, `read_File_count_char.py` | Contain a hard-coded Windows path to `evenOdd.py`; replace it with a path available on your machine before running. |
| `findinfile.py`, `findinfile1.py` | Read `findsomething.txt` from the working directory; create the file or update the path before running. |
| `cmd_argumant.py` | Intends to read two positional integers, but currently references `sys.arg` rather than Python's `sys.argv`; correct that typo before using command-line arguments. |
| `pong_game.py` | Opens a Pygame window and needs the optional `pygame` dependency. Close the window to exit. |
| `wiki_data.py` | Makes Wikipedia API calls and needs network access plus the `wikipedia` package. |

## Keep experiments isolated

When adapting an exercise, copy the file first and use an explicit input path. That preserves the original example and makes it easier to distinguish a code change from an environment-specific change.
