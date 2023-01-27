We follow a system of shared terminology for communicating priority of code review feedback named 'MoSCoW'. It involves prefixing the comments with the following terms:

1. M: **Must have** - this has to be changed to be approved. These are errors that either go against the coding standards of the team or are clearly just incorrect and will lead to a bug. These can't be ignored.
2. S: **Should have** - these are things that would be an obvious and clear improvement. You have to give a reason to ignore this and the code reviewer has to agree. A third party can be brought in if needs be.
3. C: **Could have** - these are for niceties that the reviewer thinks would improve the codebase in some way but are probably going above and beyond what the task requires. If they have an idea for a slightly better function name or they want to leave a comment but aren't all that bothered if you take the advice then this is the prefix to use. These can be ignored without a reason given.
4. W: **Would have** - these are reserved for the "I wouldn't have done it this way" comments that might require lots of rework but are 100% personal preference. These rarely get used because a 'would' is really just the reviewer being given space to express their thoughts. An ideal usage of this is to educate a junior member of the team and perhaps follow up with a conversation around it post review.

For example -
A dev used `for` loop instead of `forEach`.

Comment on the PR can be:
`S: Use forEach here to avoid off by one errors and aid understanding of loop conditions`

More on this system [here](https://itnext.io/pragmatic-code-review-driven-by-moscow-and-fece-techniques-cdf50eb7cc0b).