---
layout: page
title: Book Quote Search
description: A C++ search tool built on a suffix tree I wrote from scratch
img: assets/img/book-quote-search-tree.png
importance: 1
category: systems
---

<!-- This wrapper stops the site's math plugin from reading dollar signs as equations. -->
<div class="mathjax_ignore" markdown="1">

**[Source code](https://github.com/lasm5605/book-quote-search)**

**Role:** Developer (solo project)<br>
**Timeline:** December 2024, final project for a data structures course<br>
**Stack:** C++ (standard library only), g++

Book Quote Search is a command-line program that searches a book for a word and returns the sentences that contain it. It runs on a suffix tree, a data structure built for fast text search, which I wrote from scratch with structs and pointers. The sample text is Chapter 1 of _Pride and Prejudice_.

Searching for `girls` returns quotes like this one:

```text
search for: girls

search results:

What a fine thing for our girls!
```

---

## What is a suffix tree?

A suffix tree stores every ending of a piece of text. For "hello," those are "hello," "ello," "llo," "lo," and "o." Endings that start with the same letters share a branch.

Any word in the text is the start of one of those endings. To find a word, you follow matching letters down from the root instead of scanning the whole text.

<img src="{{ '/assets/img/book-quote-search-tree.png' | relative_url }}" alt="Suffix tree for the word hello. The root has branches for hello, ello, l, o, and the end marker. The l branch splits into two leaves because hello contains two l's." style="width: 100%; height: auto;" />

_The two endings that start with "l" share a branch, then split._

## How it works

1. **Split the text into sentences.** The program reads the chapter, breaks it at each period, exclamation point, or question mark, and tidies stray spaces and quotation marks.
2. **Build a tree for each sentence.** Each sentence gets its own suffix tree, 60 in all for the chapter.
3. **Merge matching branches.** A cleanup step finds neighboring branches that start with the same letter and moves them under a shared one.
4. **Search every tree.** When a tree contains the search word, the program prints that tree's sentence.

## Key decisions

- **One tree per sentence.** A single tree for the whole chapter would show where a word appears, but I'd still have to work out which sentence it came from. With separate trees, a match leads straight to its quote.
- **No libraries for the tree.** I built the nodes, edges, and search myself, because understanding the structure was the point of the project.
- **Visible trees.** The program prints every tree it builds. I compared that output with [VisuAlgo's suffix tree tool](https://visualgo.net/en/suffixtree) to check my work.

---

## Finding and fixing a search bug

Checking the program against a plain text search showed that it was missing quotes. It never returned a wrong sentence, but it found only 85% of the right ones.

The bug was in how the search moved through the tree. Each time it went down a level, it skipped the first branch there. If the word continued along that branch, the search never saw it. The fix was a single `continue` statement, so the search starts each new level from its first branch.

Results for all 341 different words in the chapter:

| Measure                                        |         Before |          After |
| :--------------------------------------------- | -------------: | -------------: |
| Matching sentences found                       | 1,006 of 1,186 | 1,186 of 1,186 |
| Words with every match found                   |     236 of 341 |     341 of 341 |
| Sentences returned that don't contain the word |              0 |              0 |

The bug was easy to miss because most searches still returned good quotes. Only a full comparison showed what was left out.

## Known issues

- **Shallow trees:** branches aren't fully merged below about two levels, so these aren't yet complete suffix trees. The search finds every word in this chapter, but a longer text could expose gaps.
- **Exact capitalization:** searching for `mister` won't find "Mister."
- **One word at a time:** the search can't handle phrases.
- **Too much output:** the program prints thousands of lines of tree details before the search prompt.
- **One chapter only:** each text has to be cleaned by hand before the program can read it.

## What I'd do next

- Turn the comparison with plain text search into an automated test
- Rebuild the trees with Ukkonen's algorithm, which handles any depth and builds each tree in time proportional to the length of its text
- Ignore capitalization and support phrases
- Hide the tree printout unless it's asked for
- Let the user choose which book to search

</div>
