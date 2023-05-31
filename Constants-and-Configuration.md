As a general rule, I will rarely use any literals in my code. 

I might make an exception for single characters or simple numerical values like 1 or 2, but even those will often be replaced with named constants to help explain what they are and why they are there.

Naming constants properly has two goals:
- Make the code more readable
- Make the code more error-proof. A typo in a named constant is evident. A typo in a "literal string" is never evident.

The named constants are named so that they reflect what they are. They also allow the reader of my code to distinguish between things that might be the same value, but mean different things. 

E.g. I might use a state machine algorithm, where `STATE_IDLE = 0` and also I will have a `LOG_LEVEL_NONE = 0`. 

If I were to use literal `0` in my code it would not always be clear whether I meant `STATE_IDLE` or `LOG_LEVEL_NONE` or some other thing that actually is just a `0`.

By naming the constants the code becomes much easier to grok.

I tend to separate my constants into two classes: 'readability' constants like `UXES.G.LOG_LEVEL_NONE`, and 'configuration' constants like `UXES.S.LOG_LEVEL`

https://github.com/zwettemaan/InDesignBrot/blob/main/InDesignBrot_helpers/shared/globals.js
https://github.com/zwettemaan/InDesignBrot/blob/main/InDesignBrot_helpers/shared/tweakableSettings.js