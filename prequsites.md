1. The "name" of the project in package.json with the same name github repo should be present
2. Your project in local must initilized as git repo with atleast one commit
4. Make sure you have `build/` directiory otherwise it will give **Error: build directory not found**
3. `git remote set-url origin git@github.com:username/repo.git` This way you will get authenticated and github allow to push the code
4. make sure you run your `build` commad that creates build. related to vite, typescript, tailwind, etc... . There should be a build/ folder and it should not be empty ( may be because of the **git by defult ignore empty folders**) 


> Note: This will only Push the code. This will not deploy to Github Pages

That much will not deploy your site. It will only push the code to the github

5. add homepage property to the package.json
6. In github you need to. repo settings > github pages > deploy from a branch > gh-pages , / (root)  > save


Make sure your repo is Public. for private repo deployment github required subscription.


This is setup is lengthy but it is like. Only one time setup. Then each time you only need to just run the command `npm run deploy` and it will push the code + deploy.




