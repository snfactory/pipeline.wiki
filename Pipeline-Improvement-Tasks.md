This is a list of "bite-sized" work can we do on the pipeline that will:

- make it easier to move the code to NERSC
- make a future large-scale pipeline refactor easier
- can be implemented in the current pipeline

### Tasks

- **git-ize code**

- preprocess + ifuio: get git versions running

- **NAG dependency**

- cubefit plan (is it actually a problem still?)
- tiger format (?)
- move hard-coded paths to environment variables (all over)
- `try ... except` statements (all over)
- PBS-specific stuff (how much is there?)