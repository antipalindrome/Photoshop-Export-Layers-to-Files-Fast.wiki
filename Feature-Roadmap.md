Some proposed features are unlikely to be implemented. See [[Refused features|Refused-Features]] page for reasons why.

Planned features (ordered randomly):

- [ ] Speed up layer retrieval. (Using ActionManager code. Regular indexing of layers is slow, very slow. Like 50ms per layer slow. In cases you have hundreds of layers and want to export just two of them that are visible, it's a problem.)
- [X] Move layer retrieval at the beginning, before the dialog shows. So useful layer count can be displayed.
- [X] Show a progress bar while executing.
- [ ] Add a cancel button for lengthy operations.
- [ ] Move format specifics to separate files if possible to improve modularity and readability. (This might not be an option in CS2. Need to research it.)
