Outside of this Wiki, developers can build documentation with [**Doxygen**](https://www.doxygen.nl/) to get fine-grained documentation on individual files and functions. We host the docs from the main branch on github [here](https://gbalatro.github.io/balatro-gba). Below is a guide on how to build and read docs locally.

# Installing Doxygen
- Follow the [official page](https://www.doxygen.nl/manual/install.html) for instructions to install Doxygen to suit your needs.

# Running Doxygen
- Clone the project locally, and in the root directory of the project run `doxygen`. 
  - This should output an html project under `doc/html`. 

# Opening HTML Docs
The html pages are all static, so you should be able to just click on it and it will open in your default browser. Otherwise, you can copy-and-paste the full file path into the browser in the format: `file://.../balatro-gba/doc/html/index.html`. Lastly, if you want to host an http server, e.g. `cd path/to/doc/html && python3 -m http.server`.

# Note
Only functions/macros/variables exposed in header files should have documentation with doxygen. In the `c` files, just make it make sense. 
We require all PRs to include documentation in Doxygen format if modifying existing functionality, or making new functions.  