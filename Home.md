# Welcome to the Bibledit Cloud wiki!
Bibledit is a multi-platform Bible translation software running on C++.

With more words, Bibledit is a web application with C++ as the backend and built-in browser engine.

It is also wrapped with "native code" when required by the platform.

(_This wiki is still a work in progress_.)

## Purpose of This Wiki

The main purpose of this wiki, as of now, is to **help you easier navigate the source tree by giving enough technical explanations**. It is not meant to be an exhaustive explanation of Bibledit's internal processes.


## Contents of This Wiki

This wiki will be divided in five parts. Four for the applications's internal logic and one for short explanations of each directories and its contents. The internal logic of Bibledit is divided in two parts: pre-runtime logic and runtime logic.

Runtime logic is basically the logic of the running phase of the program. So pre-runtime is anything that happens before the running phase of the program. The term "pre-runtime" is used instead of "compilation" because there are the configuration process that can be modified and can affect compilation and runtime.

These are the main pages for this wiki:

1. [Pre-runtime Logic - Configuration](https://github.com/bibledit/cloud/wiki/Configuration)
2. [Pre-runtime Logic - Compilation](https://github.com/bibledit/cloud/wiki/Compilation)
3. [Runtime Logic - Server Communication](https://github.com/bibledit/cloud/wiki/Server-Communication)
4. [Runtime Logic - Page Generation](https://github.com/bibledit/cloud/wiki/Page-Generation)
5. [Index of Directories](https://github.com/bibledit/cloud/wiki/Index-of-Directories)