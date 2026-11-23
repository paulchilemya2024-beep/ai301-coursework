I fixed a password-verification bug in an open-source Python project and built the tool that checked my own pull request before I opened it.

The bug: a function meant to safely verify passwords crashed with an unhandled exception instead of failing safely when given a malformed hash. I reproduced it, traced it to one unguarded line, and opened a fix.

Along the way I wrote a rubric-driven checker that grades a draft pull request — its code diff, its tests, its description — against the plan behind it, before the PR goes out. My first version wrongly rejected almost every pull request I tested it on, because two of its rules quietly assumed every project uses the exact same test commands and disclosure policy as my own. I rewrote those rules to judge each project by its own actual standards instead, and the tool went from passing 13 of 20 test cases to 20 of 20.

Running the finished checker on my real draft, it caught a detail I'd have otherwise gotten wrong, and gave me the confidence to open the fix as a real pull request.

This taught me that a good review tool has to judge each case by its own context, not by the one example it was built from — and that's just as true for a human reviewer as it is for code.

Open PR: https://github.com/codepath/pathreview-ai301-fa26-s3/pull/271

#opensource #python #softwareengineering
