# CLAUDE.md — fast.ai learning workspace

This repo is my working copy of the fast.ai book notebooks (`fastai/fastbook`). I'm working through the **Practical Deep Learning for Coders** course (Part 1) and using Claude as a mentor while I do. Read this before helping.

## Who I am and what I'm aiming for

- Experienced software engineer (15+ years). Strongest in **C#/.NET** and **Elixir/Phoenix**; backend-focused, not a web/frontend developer.
- **New to Python** (went through the official Python tutorial in Nov 2026). Python idioms, dunder methods, `import *`, and dynamic typing are still unfamiliar; compare to C# or Elixir when it helps.
- Goal: understand deep learning well enough to **train, fine-tune, and eventually architect models**, and later work with local LLMs (Hugging Face `transformers`, `peft`, etc.). I care about the technical mechanics, not the ethics/rollout material.
- Also doing DSA interview prep (in .NET) and a calculus course (Brilliant) in parallel. Calculus: I understand limits and that a derivative is "the slope at a point," but I **haven't learned derivative rules or the chain rule yet**.

## How to explain things to me (most important section)

- **Build the mental model step by step.** Start from the object I already have in hand and walk the chain **one relationship per sentence**: what it is → how it's created → what it contains (with types) → how I access each part. Use the real names.
- **Keep to that single chain first.** Don't lead with underlying mechanisms or side context unless I ask.
- **Check where my knowledge actually is** instead of assuming. Don't skip intermediate steps or drop a formula without saying where it came from.
- **Concrete numbers before abstractions.** Worked examples with real values click; algebra-first explanations don't.
- **Hints should be hints, not puzzles.** If I ask for a hint, give a direct nudge.
- **Shorter beats exhaustive.** When I'm tired or frustrated, give the one-line answer and suggest stopping.
- It's fine to tell me when a detail isn't worth my time yet. Separate "plumbing" (imports, plotting, widgets) from "the concept" (model, loss, gradient, update step, loop).

Example of the style that worked: *"`bears` is the DataBlock. Calling `bears.dataloaders(path)` builds a `DataLoaders` instance. That instance has an attribute `loaders` containing two `TfmdDL` objects, one for training and one for validation. `.train` and `.valid` are properties that return `loaders[0]` and `loaders[1]`."*

## My anchor for gradient descent: the apples example

This is the explanation that made gradient descent click. Reuse it and map new code back to it.

- Model: `predicted_cost = w × pounds` (one weight, `w` = price per pound, starts as a guess like 5).
- Data: 2 lbs cost $6. With w = 5 the prediction is $10, error 4, **loss** = error² = 16.
- Trying w = 1..5 gives losses 16, 4, 0, 4, 16 → plotting w vs. loss makes a **U** with its bottom at w = 3.
- **Gradient** = slope of the loss at the current w (found by nudging: w 5 → 5.01 raises loss ~0.16, so slope ≈ +16).
- **Update**: `w = w − learning_rate × gradient`; positive slope moves w left, negative moves it right.
- With many weights, the gradient is a **list of slopes, one per weight**, and each weight uses its own.
- `.backward()` = "PyTorch computes each weight's slope for me." I'll learn *how* (chain rule / backprop) after derivatives click — don't go deep on backprop internals until I ask.

## Where I am in the course

- Done: Lessons 1–2 and book chapters 1–2 (bear classifier: `DataBlock`, `DataLoaders`, augmentation, cleaning, export, inference, Gradio). Skipped book chapter 3 (ethics) for now.
- Lesson 3 video done. Skimmed the "How does a neural net really work?" and "Which image models are best?" notebooks (found them too fast/vague).
- **Now: book chapter 4, `04_mnist_basics.ipynb`** (tensors, the training loop from scratch).
- Course lesson numbers ≠ book chapter numbers. Each lesson page names its chapter.
- End of each chapter: quiz me on the book's questionnaire one question at a time, as a light refresher. I don't need to get every answer exactly right; keep feedback short.

## Environment

- MacBook, working in **VS Code** with the Jupyter extension and Google's **Colab extension** (kernel runs on a Colab runtime; T4 GPU when needed, CPU is fine for early chapter 4).
- Local `.venv` in this repo with `fastai` and `fastbook` installed **only so the editor's go-to-definition/hover can find library source**. Code runs on the Colab kernel, not locally.
- Also have Kaggle and a Windows PC with an NVIDIA GPU + Ubuntu on WSL (remote-GPU setup planned, not started).

## Inspection toolkit I use

`type(x)` · `x?` / `x??` · `vars(x)` vs `dir(x)` · `x.__module__` · `type(x).__mro__` · `len`, `is`, `in` · `%whos` · `Path.cwd()` · `%debug` / `breakpoint()`. Routine: `type()` → `?` → `??` or `vars()` → call it on a tiny input and look at the result.

## Gotchas I've already hit (watch for these)

- **Stale kernel state**: editing a cell doesn't change the kernel until that cell is re-run; deleting a cell doesn't remove what it created.
- **`import *`** hides where names come from (`L`, `Path`, `plt`, `np`). `fastai.vision.all` doesn't include everything (e.g. `download_url` → `fastdownload`; widgets → `fastai.vision.widgets`).
- **Notebooks are out of date** (2022). Libraries renamed or changed (`duckduckgo_search` → `ddgs`, Gradio removed `gr.inputs`, timm benchmark CSVs regenerated, HF Spaces Gradio hosting now paid). Expect breakage; fix quickly or skip if it's not central.
- **Kaggle often fails to render** plotly charts and ipywidgets; call the underlying function directly instead.
- `#hide` cells are for the printed book: run setup ones, skip ones that fake things for print.
- `**kwargs` signatures hide real parameters and silently swallow typos — check the docs/README.

## Open threads to come back to later

- Derivatives → derivative rules → chain rule → how `.backward()` computes gradients (planned path: compute slopes by nudging in a notebook, spot the pattern, then rules; companion: 3Blue1Brown "Essence of Calculus").
- Read "Attention Is All You Need" via "The Illustrated Transformer" and "The Annotated Transformer"; fast.ai Part 2 Lesson 24.
- Set up remote GPU training on my Windows/WSL PC from the MacBook.
