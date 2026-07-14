# Chenko MIT 6.S191 Learning Workspace

This repository is a learning fork of MIT 6.S191: Introduction to Deep
Learning. The original course, authorship, copyright notices, and MIT license
must remain intact.

## Repository layout

- `upstream/master` — official MIT course history; never commit personal work here.
- `chenko-learning` — stable base for notes, setup, and completed milestones.
- `chenko/lab1-music-generation` — neural-network foundations and music generation.
- `chenko/lab2-computer-vision` — MNIST, facial detection, and model debiasing.
- `chenko/lab3-llm-finetuning` — LLM fine-tuning and evaluation.
- `chenko/final-ai-project` — original portfolio project built from course concepts.

## Learning workflow

1. Watch the corresponding lecture and review its slides.
2. Open the unfinished notebook rather than the solution notebook.
3. Run the notebook in Google Colab with a Python 3 GPU runtime when available.
4. Complete each `TODO` independently and record why the implementation works.
5. Compare against the provided solution only after completing an attempt.
6. Save experiments and explanations on the matching `chenko/` branch.
7. Keep MIT attribution in derived notebooks and documentation.

## Progress

- [ ] Lecture 1: Introduction to Deep Learning
- [ ] Lecture 2: Deep Sequence Modeling
- [ ] Lab 1: Python neural networks and music generation
- [ ] Lecture 3: Deep Computer Vision
- [ ] Lecture 4: Deep Generative Modeling
- [ ] Lab 2: Vision and debiasing
- [ ] Lecture 5: Deep Reinforcement Learning
- [ ] Lecture 6: New Frontiers
- [ ] Lab 3: Fine-tune an LLM
- [ ] Lecture 7: The Three Laws of AI
- [ ] Lecture 8: AI for Science
- [ ] Lecture 9: Massively Parallel Training
- [ ] Original final project

## Final project direction

Build an original AI-assisted Unreal Engine development tool that applies at
least one course technique to a ChenkoAI or GhostNet2 workflow. Candidate
directions include classifying build errors, analyzing asset metadata,
recommending editor actions, or evaluating generated content. Keep proprietary
game assets and production secrets outside a public repository.

## Updating from MIT

Fetch official changes without rewriting personal work:

```bash
git fetch upstream
git switch chenko-learning
git merge upstream/master
```

Resolve any conflicts on `chenko-learning`, then merge that branch into the
active lab branch.

## Publishing to a personal GitHub fork

After creating an empty personal fork or repository, add it as `origin`:

```bash
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin chenko-learning
git push origin chenko/lab1-music-generation
git push origin chenko/lab2-computer-vision
git push origin chenko/lab3-llm-finetuning
git push origin chenko/final-ai-project
```

The `upstream` remote must continue to point to the official MIT repository.
