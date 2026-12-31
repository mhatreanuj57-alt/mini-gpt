# Check checkpoint and tokenizer compatibility

## Match vocabulary dimensions

Compare the saved vocabulary length with the number of rows in the token embedding matrix.

A mismatch indicates incompatible artifacts. Use the vocabulary written with this checkpoint.

## Round trip multilingual text

Encode and decode a short Devanagari phrase composed of known training characters.

Compare code points before and after decoding to catch lost combining marks.

## Check unseen characters

Insert one character outside the saved vocabulary into a known prompt.

Record whether the tokenizer rejects or substitutes it. Verify it never selects an unrelated valid character silently.

## Confirm context size

Compare the saved model configuration against the positional embedding length.

Use a prompt spanning that boundary to confirm generation handles long context without invalid indices.

## Check restored weights

Evaluate a fixed token sequence before saving and after reloading in evaluation mode.

Compare logits within a stated tolerance on the same device. Sampling adds noise to this comparison.
