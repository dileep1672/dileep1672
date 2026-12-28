# Merge Lens

A Python CLI for reviewing Git conflicts one file at a time. It can resolve simple cases offline and ask Ollama for a suggestion when both branches changed the same code.

### One line, two intentions

In [the example](example.txt), one branch increases the timeout and the other adds retries. Choosing either side loses a change. A candidate that preserves both looks like this.

~~~python
def fetch(url):
    return get(url, timeout=10, retries=3)
~~~

This is an illustrative target. Model output varies.

### Try it

Use Python 3.10+ from the directory containing this README. The tests use the standard library and simulate the model response.

~~~sh
git clone https://github.com/dileep1672/dileep1672.git
cd dileep1672/merge-lens
python3 -m unittest -v
python3 lens.py example.txt
~~~

The last command deliberately stops with a review request because both sides changed. For AI suggestions, start [Ollama](https://ollama.com/), then run the following commands.

~~~sh
ollama pull qwen2.5-coder:3b
python3 lens.py example.txt --model qwen2.5-coder:3b --out candidate.py
~~~

Inspect the printed diff and compare the new file with the target above. Omit `--out` for preview only. Existing files are never overwritten.

### How it works

1. Validate seven-character Git markers in UTF-8 text, including optional diff3 ancestors.
2. Keep identical edits or take the changed side when the other matches the ancestor.
3. With `--model`, send each remaining block and up to three surrounding lines on each side to Ollama on loopback. Use a local model for private code. Context may contain secrets.
4. Reject malformed replies and conflict markers before assembling a candidate. An empty list means deletion.

Review every suggestion and run your project tests before applying changes. Model output can omit behavior or introduce bugs. The CLI never executes, stages or commits code. Nested markers, binary files and custom marker lengths are unsupported.
