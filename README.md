# Is next-token prediction a universal objective function for intelligence?

## Machines

If a transformer is forced to predict the next token perfectly across a massive corpus, it cannot cheat. It has to learn the underlying structure of the world encoded in that text.

To predict:

> "The ball rolled off the table and fell to the _"

the model must compress some rudimentary physics.

To predict legal judgments, it must compress legal logic.

In this framing, intelligence is not explicitly trained. It becomes the minimal internal model required to succeed at the prediction task.

The catch is that this internal model is built entirely from *statistical co-occurrence in text*.

## Humans

Humans also predict, but not mainly in the form of text tokens. We predict causal consequences.

Intelligence is not just pattern matching through next-token continuation. It is causal decomposition and reconstruction.

Real problem-solving requires breaking things down to first principles, understanding causes, and then building upward from there.

## Why this matters

This is why LLMs can mimic reasoning while still struggling with true first-principles innovation.

They are very strong at continuing patterns that look like reasoning.

But looking like reasoning is not the same as understanding causes deeply enough to derive something new from the ground up.
