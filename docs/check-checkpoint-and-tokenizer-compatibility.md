# Check checkpoint and tokenizer compatibility

## Match vocabulary dimensions

Compare the saved vocabulary length with the number of rows in the token embedding matrix.

A mismatch indicates incompatible artifacts. Use the vocabulary written with this checkpoint.

## Round trip multilingual text

Encode and decode a short Devanagari phrase composed of known training characters.

Compare code points before and after decoding to catch lost combining marks.
