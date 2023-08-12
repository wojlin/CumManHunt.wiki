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
* it's strongly recommended to use vs code in this project
> vs code can be downloaded [here](https://code.visualstudio.com/download)
* use doxygen strings to describe what your function or class does
> doxygen addon for vs code can be downloaded [here](https://marketplace.visualstudio.com/items?itemName=cschlosser.doxdocgen)
* use google tests and c++ Test Mate wor writing unit tests for your code
> google tests and c++ TestMate for vs code can be downloaded here: <br>
> [C++ TestMate](https://marketplace.visualstudio.com/items?itemName=matepek.vscode-catch2-test-adapter)  
> [google tests](https://github.com/google/googletest)