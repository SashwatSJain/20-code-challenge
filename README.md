![20 code challenge: twenty short Python puzzles, solved in one day](docs/readme/banner.png)

My answers to 20 of the [w3resource Python puzzles](https://www.w3resource.com/python-exercises/puzzles/index.php),
written on 24 October 2022. The plan was 50.

Each file starts with the question as a comment, then the answer. Run any of them on its own:

```bash
python3 code-10.py
```

It prints `[0, 1, 2, 3, 7, 8, 9]`: the positions of the numbers below 50 in its list.

## A few to look at

- [code-4.py](code-4.py): build stone piles that stay odd or stay even.
- [code-10.py](code-10.py): find where the numbers fall below a limit.
- [code-17.py](code-17.py): find every position of a number in an uneven matrix.

## Good to know

- `code-20.py` is wrong. It repeats the answer to `code-10.py` instead of finding where the numbers drop.
- `code-7.py`, `code-8.py` and `code-9.py` have small bugs, such as an extra empty group when the brackets are split.
- `filemaker.py` made the empty files. Running it again wipes all 20 answers.
