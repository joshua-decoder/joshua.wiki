## Projects

1. Fix multithreaded Joshua (sentences should be placed in a queue that threads pop and deposit somewhere; deposits would then be assembled sequentially)

2. Clean up the input handling routines (HackishSegmentParser, SAXSegmentParser, PlainSegmentParser)

3. LM stuff:
   - fix the vocabulary mapping
   - use a proper UNK
   - get rid of SRILM

