# LatexEnvironment
### goal
- create a simple portable environment for 
  - compiling .tex to .pdf (incl. recompiling when .tex changes)
  - serving the .pdf for viewing in a browser (incl. reloading when .pdf changes)
### usage
- run `docker-compose up` in the project directory
- the pdf will be served at `localhost` (not at `http://127.0.0.1:8080` as it says in the terminal – this is due to this message coming from within the container, where it is being served at `localhost:8080`)
- edit the .tex in your text editor of choice, hit save (or turn on auto save), and view changes live in your browser of choice (albeit with a slight delay)
