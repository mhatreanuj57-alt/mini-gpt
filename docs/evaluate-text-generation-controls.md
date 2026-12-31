# Evaluate text generation controls

## Isolate temperature

Keep checkpoint, seed, prompt and token count fixed. Generate samples with two positive temperatures.

Archive both settings beside their outputs. Compare several seeds before interpreting repetition.

## Check top-one sampling

With top-k set to one, inspect the first generated token for a prompt with a unique maximum score.

The token should match the largest logit regardless of positive temperature.

## Check output length

Request a short continuation and count generated token IDs separately from the prompt.

Account for any early stopping condition before reporting a length mismatch.

## Inspect repetitive output

Count repeated four-character spans in equal-length continuations from two checkpoints.

Use identical sampling parameters to isolate training changes from decoding changes.

## Compare prompt boundaries

Generate from otherwise identical prompts ending with a space and a newline.

Log the final input IDs. Character-level tokenization can distinguish those prompts even if the terminal hides whitespace.
