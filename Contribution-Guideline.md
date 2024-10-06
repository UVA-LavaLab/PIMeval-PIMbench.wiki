### Release Management
* A semantic release will be created at [this Release page](https://github.com/UVA-LavaLab/PIMeval-PIMbench/releases) once the repo reaches a stable milestone.


### Branch Management
* Main branch
  * In this PIMeval-PIMbench repo, the `main` branch is the stable branch with tight code control. Developers need to submit pull requests (PRs) and get code review approval before check in to this branch. All check-ins to main branch need to be well tested.
* Development branches
  * The `dev-*` branches are for collaborative development of various features. There is no PR or code review requirements, and collaborators are responsible for smooth and fast collaboration. If needed, one can still submit PRs and schedule code reviews for dev branches.
  * Once a `dev-*` branch reaches a good shape, i.e., when features are well designed, finalized, and tested, it can be merged into main branch.


### Code Format
* Google C++ Style Guide: https://google.github.io/styleguide/cppguide.html
* General code design
  * In general, keep it simple and straightforward
  * Name classes, functions and variables clearly
  * `using namespace std;` is not recommended. Using explicit `std::` can help to differentiate builtin functions.
* Some common format issues to avoid
  * Trailing spaces
  * Inconsistent indentation
  * Missing new line at the end of a file

### Pre-commit testing
* When modifying PIMeval infrastructure, please run below tests to make sure all PIMeval behavior changes are well captured:
  * tests/test-functional/run-pre-commit-tests.sh

### Submitting A Pull Request (PR)
* Before submitting a PR, ensure you have fetched the latest changes from the main branch and run `make clean` followed by `make` to build the entire project and verify that no existing functionality is broken.
* A small, focused PR is highly recommended. While it's understood that certain key features may require larger changes, try to keep each PR as concise as possible for easier review.
* Clear and descriptive commit messages explaining the purpose and scope of the changes is welcomed. And if you are wondering, we don't mind a dash of humor! 
* If your PR addresses a specific issue, be sure to reference it in the description (e.g., “Fixes #123”).
* Make sure to test your changes and, if applicable, add or update any relevant tests to ensure coverage.
* Review your code for style and consistency with the coding standards before submitting the PR.

### Github Tips
* Code conflict merging is common and important. When seeing a code conflict, please make sure to merge code properly without breaking others' work.
