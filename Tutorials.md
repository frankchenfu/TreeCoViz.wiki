This page provides a tutorial for our software, specifically for release version `0.1.0`.

## Quick Start

1. Prepare two trees that you want to compare for commonalities.
2. Format the trees using the [Newick format](https://en.wikipedia.org/wiki/Newick_format).
3. Paste the Newick-formatted tree strings into the text boxes labeled `The first tree` and `The second tree`.
4. Click the <code>&#11165;COMPARE</code> button.
5. The visualized results will be displayed. You can also download the images.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/39e9cdb0-604f-42bb-b42e-42b4e9deea9a">
<img width="600" alt="image" src="https://github.com/user-attachments/assets/196ae3a7-1063-4dda-88de-bb51d522af9c">

## Additional Features

### Highlighting Multiple Common Sub-Trees

By default, the largest common sub-tree is highlighted in the result, as it often best reflects the similarity between two phylogenetic trees.

However, in some cases, highlighting more common sub-trees—referred to as a common forest—can provide additional insights, such as grouping of genes or species. To accommodate this, we offer an option to highlight up to 5 common sub-trees.

You can adjust this setting by going to `SETTINGS` (dropdown button) - Turn on `Change plot options` (default) - `Highlight the largest x subtrees(s) in the plot`.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/4032ec8d-e402-4d64-9de7-af79bb2daae2">

### Displaying Edges Proportionate to Weight/Length

In biological contexts, the length (or weight) of tree edges often has specific meanings. The `Weighted edge` option allows you to plot trees with edges proportional to their specified lengths.

If no length is specified, all edges are assumed to be identical, which can still provide useful information by reflecting the distance from the root to the leaves (as shown on the left).

However, if some edges are too short and others too long, the plot might become cluttered (as shown on the right), which could be challenging to interpret.

You can adjust this setting by going to `SETTINGS` (dropdown button) - Turn on `Change plot options` (default) - Check `Weighted edges`.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/ff20539c-19fe-4782-975c-cd7c4794c2d0">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/71b94253-3309-4998-a509-46743bf94f6c">