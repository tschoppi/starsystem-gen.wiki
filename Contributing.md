## How can I contribute to this cool project?

Just fork the repository here on GitHub. Then, create a branch off of the master branch (name your branch according to what you want to do) and do all changes in that branch.

Eventually, when you think it is ready to have a discussion about your changes, open a pull request from your branch to the main repository. This will start the review and discussion process. And then, hopefully, your branch gets merged into the main repository and everybody is happy!

## A note on code conventions

We adhere to [PEP8](https://www.python.org/dev/peps/pep-0008/) and lint our code with `flake8`. There is a pre-commit hook file which you can use so that you cannot even commit the code if it doesn't adhere to our standards. It's that easy!

We use docstrings to document the code wherever possible. The docstrings have the following format (see Issue [#41](https://github.com/tschoppi/starsystem-gen/issues/41) for the full discussion concerning documentation):

```
def someMethod(self, arg1, arg2) -> Any:
"""
This explains, on one line, what someMethod does.

:param arg1: This explains what arg1 should be, what happens to it, etc.
:param arg2: It does not hint at types, though.
:type arg1: This is for type hinting!
:type arg2: For all params, of course.
:return: Explains the return value. 

This is a longer explanation of what someMethod accomplishes, which can also be
split onto several lines. Hard wrapping the lines may be considered, a width of 
80 characters, the standard terminal width, is the golden standard.
"""
```