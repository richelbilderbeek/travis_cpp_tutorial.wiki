Welcome to the travis_cpp_tutorial wiki!

# Developer Notes

The tutorial is in a repository that uses other repositories as [Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules). Both the [MkDocs](https://www.mkdocs.org/) [Snippets](https://facelessuser.github.io/pymdown-extensions/extensions/snippets/) extension and displaying documentation off-line requires files to be local.

* Execute the following command from the directory to have the branch tree installed in:

`git clone -b Development --recurse-submodules https://github.com/flywire/travis_cpp_tutorial`

* To update:

`git submodule update --init --recursive`

* Install MkDocs and extensions in Python:

`pip3 install mkdocs mkdocs-material mkdocs-material-extensions pymdown-extensions markdown-blockdiag`

* MkDocs at: https://www.mkdocs.org/

* [About block diagrams extension](https://alinex.gitlab.io/env/mkdocs/#diagrams)