<div align="center">

# Mad Libs Generator

**A small Python exercise in text templates, parsing and string substitution.**

![Python](https://img.shields.io/badge/Python-CLI-3776AB?style=flat-square&logo=python&logoColor=white) ![Status](https://img.shields.io/badge/Project-Learning%20exercise-64748b?style=flat-square)

</div>

## Intended workflow

Read a template from `story.txt`, identify angle-bracket placeholders, prompt for replacement words, and render the result.

```text
The <adjective> fox visited a <place>.
```

## Run

```bash
git clone https://github.com/Kshitij2011-spec/Madlibs-Generator.git
cd Madlibs-Generator
python madlibs_generator.py
```

Use Python 3.12+ for the current nested-quote f-string syntax.

## Current implementation and limitations

[madlibs_generator.py](madlibs_generator.py) contains the exercise. The current parser assigns `tuple(word)` while scanning a placeholder, which splits the last token into characters rather than collecting complete placeholders. This is a known learning-stage limitation; the intended example above describes the desired behavior, not a verified working transcript.

Next steps: collect complete tokens, de-duplicate repeated placeholders, test multiple placeholders and malformed templates.
