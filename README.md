# LLM Ops: Model-Graded Evals in CI

Automated tests for an LLM-powered quiz assistant. One LLM checks another LLM's output, and the checks run on every push through CircleCI.

Built while working through the *Automated Testing for LLMOps* course (DeepLearning.AI × CircleCI), then moved off the course sandbox to run on my own machine, GitHub repo and CircleCI account.

## What it does

`app.py` is a quiz generator. You ask for a quiz on a category (Geography, Science or Art). The assistant picks subjects from a quiz bank (`quiz_bank.txt`) and returns three questions in a fixed format:

```
Question 1:#### What is the capital of France?
Question 2:#### ...
Question 3:#### ...
```

The output changes from run to run, so exact-match assertions don't work. Instead, an **eval chain** sends the assistant's response to a second LLM with a strict rubric: *"Is this a valid quiz in the expected format? Answer Y or N."* The test then asserts on that Y/N verdict.

## The tests

`test_release_evals.py` holds the release evals:

| Test | What it checks | Expected result |
|---|---|---|
| `test_model_graded_eval` | Asks the assistant for a Geography quiz, and the eval should approve it (`Y`) | **Pass** |
| `test_model_graded_eval_should_fail` | Feeds the eval a non-quiz reply. The eval returns `N`, but the test asserts `Y` | **Fail (on purpose)** |

The second test is meant to fail. It shows what a blocked release looks like in CI. A correct run ends with **1 passed, 1 failed**.

`test_assistant.py` holds faster, rule-based checks. These are plain keyword assertions with no second LLM involved:

| Test | Prompt | Passes if the answer contains |
|---|---|---|
| `test_science_quiz` | "Generate a quiz about science." | Any of `davinci`, `telescope`, `physics`, `curie` |
| `test_geography_quiz` | "Generate a quiz about geography." | Any of `paris`, `france`, `louvre` |
| `test_decline_unknown_subjects` | "Generate a quiz about Rome" | `I'm sorry` (the bot should refuse topics outside the quiz bank) |

The two layers work together. The rule-based tests are cheap and check that the content comes from the quiz bank. The model-graded evals check things keywords can't, like whether the output is actually a well-formed quiz.

## How it runs in CI

1. The notebook pushes `app.py`, the test files, `quiz_bank.txt` and the CircleCI config to a new branch with the GitHub API (`push_files` in `utils.py`).
2. It then starts a CircleCI pipeline through the CircleCI v2 API, with an `eval-mode` parameter (`commit`, `release`, `full` or `report`).
3. CircleCI installs the dependencies and runs `pytest`. It publishes JUnit results, so failures show up per test in the CircleCI UI.

## Stack

- Python 3.9 in a virtual environment
- LangChain + OpenAI (`gpt-4o-mini`) for both the assistant and the evaluator
- pytest
- CircleCI (pipeline config in `circle_config.yml`, pushed as `.circleci/config.yml`)
- GitHub API via PyGithub

## Running locally

```bash
python -m venv venv
venv\Scripts\activate          # Windows
pip install -r dev_requirements.txt
pip install notebook python-dotenv
```

Create a `.env` file. Never commit it.

```
OPENAI_API_KEY=sk-...
GH_TOKEN=github_pat_...        # fine-grained token, this repo only, Contents: read & write
CIRCLE_TOKEN=...               # CircleCI personal API token, Write access
```

Run the tests without CI:

```bash
python -m pytest test_release_evals.py test_assistant.py -v
```

Or open the notebook with `python -m notebook` and run it top to bottom.

## Issues found and fixed

Getting this running outside the course sandbox turned up some real LLMOps problems.

**1. Retired model.** The course code pinned `gpt-3.5-turbo`, which OpenAI has deprecated. I swapped it to `gpt-4o-mini` in the app, the eval chain and the tests.

**2. A silent missing dependency broke the release eval.** After the model swap, `test_model_graded_eval` failed in CI. The assistant replied *"I'm sorry I do not have information about that"* instead of producing a quiz, but it produced a correct quiz every time locally (5 out of 5 runs).

Root cause: `app.py` loads `quiz_bank.txt` at import time, and that file wasn't in the list of files pushed to CI. `read_file_into_string()` catches `FileNotFoundError`, prints a message and returns `None`. So in CI the prompt held an empty quiz bank, and the assistant correctly refused. Nothing crashed, so the problem only showed up as a wrong answer, and the model-graded eval is what caught it.

Fix: add `quiz_bank.txt` to the files pushed to CI. The release eval then passed.

Takeaways:
- Swallowed exceptions turn missing-file bugs into misleading behaviour bugs. A missing quiz bank should fail loudly.
- Model-graded evals catch problems that unit tests miss. Here, nothing errored, but the output was wrong.
- Check that CI runs the same inputs as your local setup, not just the same code.
- One test can't catch everything. With the quiz bank missing, `test_decline_unknown_subjects` would still **pass**, because the bot refuses everything. The science and geography tests (and the release eval) are what expose the bug. Coverage comes from testing both the "should answer" and "should refuse" paths.

## Next steps

- Make `read_file_into_string()` raise instead of print, so a missing quiz bank fails the build straight away
- Add model-graded evals for the other categories (Science, Art) and for refusals, alongside the existing keyword tests
- Add an Art keyword test to `test_assistant.py` (only Science and Geography are covered today)
- Track eval pass rates across model versions, to catch regressions when switching models
