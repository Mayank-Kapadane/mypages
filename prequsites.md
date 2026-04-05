1. The "name" of the project in package.json with the same name github repo should be present
2. Your project in local must initilized as git repo with atleast one commit
4. Make sure you have `build/` directiory otherwise it will give **Error: build directory not found**
3. `git remote set-url origin git@github.com:username/repo.git` This way you will get authenticated and github allow to push the code
4. make sure you run your `build` commad that creates build. related to vite, typescript, tailwind, etc... . There should be a build/ folder and it should not be empty ( may be because of the **git by defult ignore empty folders**) 