# Python style guide
- created by jkang (2025-09-28)


## Core Principles
- Don't overuse emojis
- Don't overuse try except to catch every errors. It's good to catch them, but don't overuse it
- Don't print everything
- Use tabs for the indentation
- Don't import modules inside a function (not preferable way)
- Use of classes are fine, but don't overuse it

## Environment Management
- Generally use 'uv' to handle python modules
    - If the project root path has .venv folder, use `source .venv/bin/activate` to activate environment
    - To install packages use `uv pip install PACKAGE` and then update requirements.txt file by `uv pip freeze >requirements.txt`
    - If uv is not activated or not used in the project root, make sure to ask for python environment setup first (e.g., use of uv, use of conda or not)

## Code Organization
- Keep functions focused on a single responsibility
- Use descriptive variable and function names
- Limit function length to ~20-30 lines when possible
- Group related functions together
- Use type hints for function parameters and return values
- Follow PEP 8 naming conventions (snake_case for variables and functions)

## Documentation
- Write docstrings for all public functions and classes
- Use clear, concise comments to explain complex logic
- Keep docstrings brief but informative
- Document function parameters and return values

## Data Handling
- Use pandas for data manipulation when working with structured data
- Prefer list comprehensions over loops when appropriate
- Use pathlib.Path for file path operations instead of os.path
- Validate input data early in functions
- Use meaningful variable names for data structures

## Plotting and Visualization
- Use matplotlib and seaborn as default
- Use plt.subplots() even for a single plot
- Have a axes variable and update that variable e.g.:
    - fig, ax = plt.subplots(1, figsize=(...), facecolor='white')
    - ax.plot(...)
    - ax.legend(...)
    - fig.tightlayout()
- Always set figure size and facecolor explicitly
- Add appropriate labels, titles, and legends to plots
- Save plots with high DPI for publication quality

## Performance and Efficiency
- Use built-in functions and libraries when available
- Avoid premature optimization
- Use generators for large datasets when memory is a concern
- Cache expensive computations when appropriate
- Prefer numpy operations over Python loops for numerical computations

## Testing and Debugging
- Write unit tests for critical functions
- Use descriptive test function names
- Use logging instead of print statements for debugging
- Test edge cases and error conditions
- Keep test files organized and well-documented