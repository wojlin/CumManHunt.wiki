### working with git:

* access to main branch is protected and you CANT push on to it
* after receiving a task on azure devops, create a branch in the format specified below:<br>
   {task number}-{task short name} <br>
   `git branch 2137-adding_stuff`
* checkout to that branch<br>
   `git checkout 2137-adding_stuff`<br>
* add files to commit after you finish work<br>
  `git add .`<br>

### code rules:
* use doxygen strings to describe what your function or class does
