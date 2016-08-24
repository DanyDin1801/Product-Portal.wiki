Using the style guide will definitely improve the quality of our code.
However, human errors are not ruled out.
Therefore, using a Task runner with a JavaScript linter would help us keep our code clean.

As task runner, I would recommend [Gulp](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md).
The idea is to create a task that runs a JS linter that checks for style guidelines, unused variables, those sort of things.