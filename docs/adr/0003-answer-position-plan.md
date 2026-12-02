# Decide answer positions before writing Items

AI models are not random. Asked to shuffle, they bunch correct answers at B and C. Instead of shuffling choices afterward, the builder first makes an Answer Position Plan, a balanced and unpredictable letter for each Item. It uses a script when one can run, and otherwise takes the next unused row of a table of ready-made sequences. It then writes each Item with its correct answer at the planned letter. Validation counts the actual positions and fails the Assessment if they're unbalanced. Fixed-Order Choices are exempt.
