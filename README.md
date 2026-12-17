# Data Scientist / Technical Case

👋 Welcome! Here's everything you need to work on the Data Scientist technical case which is part of HarfangLab's recruitement process.

## About the interview

The technical case is primarily a discussion support for the onsite technical interview. The topics are intentionally dense, especially considering that the preparation period may be very short. The goal isn't to cover everything exhaustively but to provide an overall understanding and let you develop the areas of work you wish. We will ask you at the beginning of the interview how much time you were able to dedicate to this preparation.

The technical case is split into two parts: a technical subject and a case study subject.

## The technical subject

We want to see code. It's important that this code can be executed. This allows us to observe your habits and understand your thought process.

ℹ️ Instead of doing the technical subject, you can share some relevant code you're proud of that you have done on a previous project.

You can submit your answers in the way that suits you best:
* By making a new private github repository and adding [Hugo Michard](https://github.com/HugoMichard) and [Benjamin Maudet](https://github.com/DaRealNim) as contributors (preferred)
* By sending a ZIP file with your code
* ...Or any other method you prefer!

⚠️ If you choose to share your answers using a github repository, don't forget to make it private !

### Exercise

You have an archive containing both malicious and legitimate binary files. The password is `infected`. You also have a Jupyter notebook to get started, with the necessary libraries listed in `requirements.txt`.

Can you build a binary classification model for these files?

### Data

**The malicious files contain their active payload. Be careful, never execute them**. For additional safety, you should work on executable files that are **not compatible** with your OS.

⚠️ If your laptop is on `Linux` or `Mac`, please use the playground in `technical-subject/windows` and download the files from [here](https://drive.google.com/uc?export=download&id=1DqaWzGtGjdCH5JhTQ0FRp95pVY3F3fXT)

⚠️ If your laptop is on `Windows`, please use the playground in `technical-subject/linux` and download the files from [here](https://drive.google.com/uc?export=download&id=1byU_5uWwGGg99YBe02pq6xOhK_1LrrVk)


## The case study subject

We propose several topics for the case study. We ask you to prepare at least one. You are free to make any assumptions you deem relevant.

ℹ️ You do not need to code anything on this subject, we only want to know how you would tackle the topic you choose.

### File semantic similarity

Suppose you have access to a dataset of `N` executable files (similar to the ones given in the technical subject). For each of these files, you are given a semantic similarity label to the `N-1` other files (1 if the files are similar, 0 if they differ sufficiently). By similarity, we don't necessarily mean bit distance: two executables can look radically different but be semantically similar, meaning that while the Hamming distance between their bits might be low, the programs might actually execute the same algorithms. This can happen due to being compiled with different levels of optimization, for different CPU architectures, due to obfuscation... Given a new, unseen before file, the goal is to search for semantically similar files in the dataset. What approach would you use? How would you evaluate it?

### Malware detection from execution traces

Suppose that instead of the raw executable files, we have access to their execution traces: the binary files were placed in a Windows virtual machine, executed, and their behavior was recorded in a format akin to what's in `example-dynamic-trace.json` (which represents the beginning of an execution trace for a single binary). We want to train a model to predict whether the trace was produced by a malicious binary or a benign binary. Describe the methods you'd use for the pipeline, going from the trace to the prediction. What kind of problems does this approach solve, and what problems does it introduce, compared to processing the files statically?